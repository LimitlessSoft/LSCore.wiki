Adding `app.Use<HandleExceptionMiddleware>()` right bellow `app.UseLSCoreDependencyInjection();` will add simple exceptions throwing mechanism to your application.

You want to return 400 error from who know where in application? Just `throw new LSCoreBadRequestException()`. Want it with message? - `throw new LSCorebadRequestException("Some user friendly message")`

Response status code is based on exception thrown as:
 - LSCoreBadRequestException - 400
 - LSCoreNotFoundException - 404
 - LSCoreUnauthorizedException - 401
 - LSCoreForbiddenException - 403
 - Any other exception - 500 (you can't return user friendly message on this one)