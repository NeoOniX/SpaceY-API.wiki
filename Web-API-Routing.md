The following routing table represents the endpoints of the Web API, the method to use, the informations to send, how / where to send these informations, and what the Web API returns.

| Route | Method | Send | Returns |
| :---: | :---: | :--- | ---: |
| **/auth/register** | **POST** | **Body :** email : *string* <br> pass : *string* <br> firstname : *string* <br> lastname : *string* <br> roles : *Array(string)* | success : *bool* |
| **/auth/login** | **POST** | **Body :** <br> email : *string* <br> pass : *string* | success : *bool* <br> token : *string* |
| **/auth/login** | **GET** | **Header :** <br> Authorization : *string* ('JWT ' + token) | success : *bool* <br> user : *object* |
| **/offers** | **GET** | **Query :** <br> people_count : *number* <br> date_start : *string* (YYYY-MM-DD) <br> date_end : *string* (YYYY-MM-DD) <br> location : *string* (optional) | offers: *Array(object)* |
| **/offers/:id** | **GET** | **Query :** <br> people_count : *number* <br> date_start : *string* (YYYY-MM-DD) <br> date_end : *string* (YYYY-MM-DD) <br> location : *string* (optional) | _id : *string* <br> location : *string* <br> title : *string* <br> short_description : *string* <br> description : *string* <br> price : *number* <br> people_max_count : *number* <br> people_period_count : *number* |
| **/offers/:id** | **POST** | **Header :** <br> Authorization : *string* ('JWT ' + token) <br> **Body :** <br> people_count : *number* <br> date_start : *string* (YYYY-MM-DD) <br> date_end : *string* (YYYY-MM-DD) <br> location : *string* (optional) | success : *bool* |