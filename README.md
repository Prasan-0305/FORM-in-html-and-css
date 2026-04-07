<!DOCTYPE html>
<html>
<head>
    <title>Student Form</title>
    <link rel="stylesheet" href="body.css">
</head>

<body>

<div class="form-box">

    <h2>Student Form</h2>

    <div class="form-group">
        <label>Name</label>
        <input type="text">
    </div>

    <div class="form-group">
        <label>Password</label>
        <input type="password">
    </div>

    <div class="form-group">
        <label>DOB</label>
        <input type="date">
    </div>

    <div class="form-group">
        <label>Email</label>
        <input type="email">
    </div>

    <div class="form-group">
        <label>Phone</label>
        <input type="tel">
    </div>

    <div class="form-group gender">
        <label>Gender</label>
        <input type="radio" name="g"> Male
        <input type="radio" name="g"> Female
    </div>

    <div class="form-group">
        <label>Address</label>
        <textarea></textarea>
    </div>

    <div class="form-group">
        <input type="submit" value="Submit">
    </div>

</div>

</body>
</html>
css
body {
    font-family: Arial;
    background-color: #f2f2f2;
}

.form-box {
    width: 320px;
    margin: 50px auto;
    padding: 20px;
    background: white;
    border-radius: 10px;
}

.form-group {
    margin-bottom: 15px;
}

label {
    display: block;
    margin-bottom: 5px;
}

input, textarea {
    width: 100%;
    padding: 6px;
    box-sizing: border-box;
}

.gender input {
    width: auto;
}

input[type="submit"] {
    background-color: blue;
    color: white;
    border: none;
    cursor: pointer;
}

input[type="submit"]:hover {
    background-color: darkblue;
}
