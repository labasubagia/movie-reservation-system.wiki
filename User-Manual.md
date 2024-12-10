# User Permissions

## Guest user
- view genres 
- view movies
- view rooms
- view showtimes
- login as a user
- register new user

## Admin user
- manage genres
- manage movies (creating movies requires genre data)
- manage rooms and their seats
- manage showtimes (creating showtime requires movie and room data)

## Regular user
- view genres
- view movies
- view rooms
- view showtimes
- manage own cart (creating cart requires showtime data)
- manage own reservation (creating reservation requires cart data)

# ER Diagram
![movie_reservation_system](https://github.com/user-attachments/assets/3ebf6b0f-9af2-4780-91a6-15f4e60e4030)

**Note**: This diagram was generated using DBeaver.

# API Docs
API Docs available in /swagger/index.html on local would be http://localhost:8000/swagger/index.html

![docs swagger](https://github.com/user-attachments/assets/c149c363-d093-4aea-8007-ba3cc628c901)