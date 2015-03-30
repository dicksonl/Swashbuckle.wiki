Controller methods can now be decorated with an Attribute to Auto-Generate the correct response model in Swagger-Ui.

Example usage:
```
[SwaggerResponseModel("Controller_Method", "400", "Description of 400 error", typeof(ModelState))]
[SwaggerResponseModel("Controller_Method_WithoutModel", "500", "Description of 500 error")]
```


