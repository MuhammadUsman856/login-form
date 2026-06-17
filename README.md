# Login Form

A simple and responsive Login Form built using **HTML5**, **CSS3** as part of my web development learning journey.

## 📌 Features

* User-friendly login form
* Username and password input fields
* Forgot Password link
* Hover effect on the login button
* Centered layout using Flexbox
* HTML5 form validation using the `required` attribute
* Clean and modern user interface

## 🛠️ Technologies Used

* HTML5
* CSS3


## 📚 What I Learned

While building this project, I practiced:

* HTML Forms
* Labels and Input Fields
* CSS Styling
* Padding, Borders, and Border Radius
* Flexbox for Centering Layouts
* Button Hover Effects
  

## 📸 Project Preview


##Future Improvements

* Responsive design for all screen sizes
* Remember Me checkbox
* Email validation
* Backend authentication using PHP and MySQL
* Database integration
* Improved UI with icons and animations

## 📂 How to Run

1. Clone this repository.
2. Open the project folder.
3. Open `index.html` in your web browser.

## 👨‍💻 Author

**Muhammad Usman**

BS Computer Science Student

Currently Learning:

* Data Structures & Algorithms (C++)
* Web Development
* JavaScript
* PHP & MySQL
* WordPress
* Git & GitHub

## 📄 License

This project is created for educational and learning purposes.
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>login Form</title>
     <style>
        
        button {
            align-self: center;
            width: 100%;
            padding: 5px 10px;
            font-size: 16px;
            background-color: #38963c;
            color: white;
            border: black solid 2px;
            border-radius: 5px;
            cursor: pointer;
        }

        button:hover {
            background-color: #45a049;
        }

        ::backdrop {
            background-color: rgba(0, 0, 0, 0.5);
        }
        .loginform {
            padding: 30px;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            border: black solid 2px;
            background-color: white;
            border-radius: 10px;
        }
        h1 {
            text-align: center;
        }
        input {
            width: 250px;
            padding: 8px;
        }
        body {
            background-color:#d8e8d8;
            margin: 0;                                          
        }
    </style>
</head>
<body>

    <div class="loginform">


        <form action="">
            <h1>Login Form</h1>
            <label for="username" >Username:</label>
            <input type="text" id="username" name="username"placeholder="Enter your username" required><br><br>

            <label for="password" >Password:</label>
            <input type="password" id="password" name="password"placeholder="Enter password" required>
            
            <br><br>
            <a href="#">Forgot Password?</a>
            <br><br>

            <button>Login</button>
        </form>

    
        

    </div>
</body>
</html>
