<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bike Service Feedback</title>
    <style>
        body {
            margin: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: url("https://images.unsplash.com/photo-1558981285-6f0c94958bb6") no-repeat center center fixed;
            background-size: cover;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }

        .container {
            width: 100%;
            max-width: 450px;
            background: rgba(255, 255, 255, 0.95);
            padding: 30px;
            border-radius: 12px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.4);
            margin: 20px;
        }

        h1 {
            text-align: center;
            color: #333;
            margin-top: 0;
        }

        .form-group {
            margin-bottom: 15px;
        }

        label {
            display: block;
            margin-bottom: 5px;
            font-weight: bold;
        }

        input[type="text"],
        input[type="date"],
        select,
        textarea {
            width: 100%;
            padding: 10px;
            border-radius: 6px;
            border: 1px solid #ccc;
            box-sizing: border-box; /* Crucial for padding */
        }

        .radio-group {
            display: flex;
            gap: 15px;
            padding: 5px 0;
        }

        input[type="submit"] {
            width: 100%;
            padding: 12px;
            background-color: #d32f2f;
            color: white;
            border: none;
            border-radius: 6px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            transition: background 0.3s;
        }

        input[type="submit"]:hover {
            background-color: #9a0007;
        }
    </style>
</head>
<body>

<div class="container">
    <h1>Bike Service Feedback</h1>
    <form>
        <div class="form-group">
            <label>Customer Name</label>
            <input type="text" name="customer_name" required>
        </div>

        <div class="form-group">
            <label>Gender</label>
            <div class="radio-group">
                <span><input type="radio" name="gender" value="male"> Male</span>
                <span><input type="radio" name="gender" value="female"> Female</span>
            </div>
        </div>

        <div class="form-group">
            <label>Date of Service</label>
            <input type="date" name="service_date">
        </div>

        <div class="form-group">
            <label>Service Type</label>
            <select name="service_type">
                <option value="general">General Service</option>
                <option value="engine">Engine Repair</option>
                <option value="oil">Oil Change</option>
                <option value="brake">Brake Service</option>
            </select>
        </div>

        <div class="form-group">
            <label>Comments</label>
            <textarea name="comments" rows="4"></textarea>
        </div>

        <input type="submit" value="Submit Feedback">
    </form>
</div>

</body>
</html>
