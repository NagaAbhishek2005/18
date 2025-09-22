<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title> Registration Form </title>
    <link rel="stylesheet" href="Regstyle.css" >
</head>
<body>
    <h2> Registration Form </h2>
    <form action="/submit" method="POST">
        <div>
            <label for="username"> Username: </label>
            <input type="text" id="username" name="username" required>
        </div> <br>
        <div>
            <label for="email"> Email: </label>
            <input type="email" id="email" name="email" required>
        </div> <br>
        <div>
            <label for="password"> Password: </label>
            <input type="password" id="password" name="password" required>
        </div> <br>
        <div>
            <label for="confirm_password"> Confirm Password: </label>
            <input type="password" id="confirm_password" name="confirm_password" required>
        </div> <br>
        <div>
            <button type="submit"> Register </button>
        </div> <br>
    </form>

</body>
</html>
