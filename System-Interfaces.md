# Login API Interface
# Login API Interface
[options="header",cols="2,3"]
|===
|Interface|Description
| logIn(user: String, password: String):bool | comprueba que el usuario y contraseña son válidos. En caso afirmativo, loguea al usuario en la app.
| signUp(user: String, password: String):bool | registra a un usuario en la aplicación y lo loguea.
|===

# SOLID API
* login(identityProvider: String, redirectUrl: String): Promise<Session>
* readData(session: Session, url: String): Promise<File>
* writeData(session: Session, url: String, File data): boolean
* deleteData(session: Session, url: String): boolean
