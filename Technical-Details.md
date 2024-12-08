This page describe several notes about technical details. This part is my notes about techincal decision in this project.

## Error Handling
Error handling is one of the important part of the application. Error means that application reaches undisireable state due to invalid input or there is something wrong when processing data. In Go, error treated as a value. 

In layered application the error passed to each layer. In this case, handler layer (rest-API Handler) will convert every kind of error into their respective categories, e.g., Internal Server Error (500), Not Found (404), or etc. 

![image](https://github.com/user-attachments/assets/81523c24-5fbf-4850-a2f8-23072eec4595)

Of course we can just manage error result in handler layer, but it would be better to limit the type of error as minimal as possible, especially error that related to external dependencies like databases. 

![image](https://github.com/user-attachments/assets/5bc87cf7-ca6b-4594-8ed0-e3ea78801384)


In this application, repository is the deeptest layer, so we need to limit kind of error of the database. This is important to treat each error differently because we don't want every error in our application become internal server error. Other than that, putting the limit function in the deepest layer will useful when we need stacktrace because it will track the root cause of the error.

```go

const (
	ErrInternal ErrType = "ErrorInternal"
	ErrInput    ErrType = "ErrorInput"
	ErrNotFound ErrType = "ErrorNotFound"
)

type Err struct {
	Type       ErrType
	Inner      error
	Message    string
	Stacktrace []Trace
}

func (e *Err) Error() string {
	return e.Message
}
```
Limit error category, too many categories will make it harder for us to convert it later into HTTP status. In my project, I usually only limit into 3 categories as base, Internal Error, Error Input/ Validation, Error Not Found. This will easily converted to HTTP response code. Next we need to create error function to limit error in the repository.

```go
func NewSQLErr(err error) error {
	if err == nil {
		return nil
	}

	var p *pgconn.PgError
	if errors.As(err, &p) {
		switch p.Code {
		case pgerrcode.UniqueViolation:
			return NewErr(ErrInput, err, "data already exists!")
		case pgerrcode.ForeignKeyViolation:
			return NewErr(ErrInput, err, "input invalid, check and try again later!")
		}
	}

	if errors.Is(err, pgx.ErrNoRows) {
		return NewErr(ErrNotFound, err, "data not found")
	}

	return NewErr(ErrInternal, err, "something went wrong")
}

// Usage in the repository
func (r *UserRepository) Create(ctx context.Context, user *User) (int64, error) {
	sql := `
		insert into public.users (email, password, role_id)
		select @email, @password, id from public.roles where name = @role
		returning id
	`
	var ID int64
	err := r.tx.QueryRow(ctx, sql, pgx.NamedArgs{
		"email":    user.Email,
		"password": user.PasswordHash,
		"role":     UserRegular,
	}).Scan(&ID)
	if err != nil {
		return 0, NewSQLErr(err)
	}
	return ID, nil
}
```

Next, converting error at the outermost layer before returned to user as respond.

![image](https://github.com/user-attachments/assets/b85463b5-5c45-40e3-9465-9276db1bd57b)

```go
func NewAPIErr(c echo.Context, err error) error {
	output := c.Get(KeyOutput)
	logInfo := map[string]any{
		"request_id": c.Response().Header().Get(echo.HeaderXRequestID),
		"url":        c.Request().URL.String(),
		"method":     c.Request().Method,
		KeyInput:     c.Get(KeyInput),
		KeyOutput:    output,
	}

	if err == nil {
		return c.JSON(http.StatusOK, Response[any]{
			Message: "ok",
			Data:    output,
		})
	}

	// convert error from the deepest layer
	code := http.StatusInternalServerError
	msg := ""
	var e *Err
	if errors.As(err, &e) {
		msg = e.Message
		switch e.Type {
		case ErrInput:
			code = http.StatusBadRequest
		case ErrNotFound:
			code = http.StatusNotFound
		case ErrInternal:
			code = http.StatusInternalServerError
			logInfo["stacktrace"] = e.Stacktrace
			if e.Inner != nil {
				logInfo["error"] = e.Inner.Error()
			}
		}
	}

	// this is echo specific error
	var h *echo.HTTPError
	if errors.As(err, &h) {
		code = h.Code
		msg = h.Message.(string)
	}

	// log when internal server error
	if code == http.StatusInternalServerError {
		logInfo["status_code"] = code
		logInfo["message"] = msg
		if _, ok := logInfo["error"]; !ok {
			logInfo["error"] = err.Error()
		}
		c.Logger().Errorj(logInfo)
	}

	return c.JSON(code, Response[any]{
		Message: msg,
		Data:    nil,
	})
}
```
If you think about it, this approach will act like a guard for the application from external world.

![image](https://github.com/user-attachments/assets/e04665ad-4277-4da2-af07-df0ae02ff93b)
