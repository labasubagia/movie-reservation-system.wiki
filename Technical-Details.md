This page describes several notes about technical details. This part is my notes about technical decisions in this project.

## Error Handling
Error handling is one of the vital parts of the application. The error means the application reaches an undesirable state due to invalid input or something wrong when processing data. In Go, an error is treated as a value. 

In a layered application, the error value is passed to each layer. In this case, the handler layer (rest-API Handler) will convert every kind of error into their respective categories, e.g., Internal Server Error (500), Not Found (404), etc. 

![image](https://github.com/user-attachments/assets/81523c24-5fbf-4850-a2f8-23072eec4595)

Of course, we can manage error results in the handler layer. Still, it would be better to limit the type of error as minimal as possible, especially errors related to external dependencies like databases. 

![image](https://github.com/user-attachments/assets/5bc87cf7-ca6b-4594-8ed0-e3ea78801384)


In this application, the repository is the deepest layer, so we need to limit the type of error. It is important to treat each error differently because we don’t want every error in our application to become an internal server error. Other than that, putting the limit function in the deepest layer will be helpful when we need a stack trace because it will track the root cause of the error.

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
Limit error category; too many categories will make it harder for us to convert it later into HTTP status. In my project, I usually only limit to 3 basic categories: Internal Error, Error Input/ Validation, and Error Not Found. This will easily converted to an HTTP response code. Next, we need to create an error function to limit errors in the repository.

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

Next, converting error at the outermost layer before returning to the user as a response.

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

	// This is `echo` specific error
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

// Example usage
func (h *ReservationHandler) Pay(c echo.Context) error {
	userID, _, _ := GetTokenInfo(c)

	ctx := c.Request().Context()

	ID, err := strconv.Atoi(c.Param("id"))
	if err != nil {
		return NewAPIErr(c, NewErr(ErrInput, err, "id invalid"))
	}

	var reservation *Reservation
	err = h.trxProvider.Transact(ctx, func(service *ServiceRegistry) error {
		reservation, err = service.Reservation.Pay(ctx, userID, int64(ID))
		if err != nil {
			return err
		}
		return nil
	})
	if err != nil {
		return NewAPIErr(c, err)
	}

	return c.JSON(http.StatusOK, Response[*Reservation]{Message: "ok", Data: reservation})
}
```
If you think about it, this approach will act like a guard for the application from the external world.

![image](https://github.com/user-attachments/assets/e04665ad-4277-4da2-af07-df0ae02ff93b)

# Testing
In testing implementation, this project uses an integration test. The database is not mocked because it is an external dependency only related to this project. In other words, this database is owned by the project. This avoids duplication of logic when testing (mock, stub). Mocking still needs to be done if the project later needs to communicate with external dependencies used by other applications.

![image](https://github.com/user-attachments/assets/d2a730c4-eb11-4404-9b47-33fa35d8c3ac)
