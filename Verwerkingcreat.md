<?php
include '';
$ = $_POST[''];
$= $_POST[''];
$= $_POST[''];



try {

    $sql = "INSERT INTO ...
            VALUES ('', '$', $, $)";
// use exec() because no results are returned
    $conn->exec($sql);
    echo "...";
} catch(PDOException $e) {
    echo $sql . "<br>" . $e->getMessage();
}

$conn = null;
?>