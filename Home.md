Update JSON format

<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => "http://localhost/api/product/update.php",
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => "",
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => "POST",
  CURLOPT_POSTFIELDS =>"{\n    \"id\" : \"659\",\n    \"name\" : \"Amazing Pillow 3.0\",\n    \"price\" : \"255\",\n    \"description\" : \"The best pillow for amazing programmers.\",\n    \"category_id\" : 2,\n    \"created\" : \"2018-08-01 00:35:07\"\n}",
));

$response = curl_exec($curl);

curl_close($curl);
echo $response;
