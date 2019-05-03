Use this code to connect to the database replacing the examples with the real server name and real user name and password.
sample code change to fit server created and user created
<?php
            $servername = "localhost";
            $username = "janedoe";
            $password = "12345";
            $dbname = "mysampledb";

            // Create connection
            $conn = new mysqli($servername, $username, $password, $dbname);
            // Check connection
            if ($conn->connect_error) {
                die("Connection failed: " . $conn->connect_error);
            }
 ?>