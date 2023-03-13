# SOLID API
* login(identityProvider: String, redirectUrl: String): Promise<Session>
* readData(session: Session, url: String): Promise<File>
* writeData(session: Session, url: String, File data): boolean
* deleteData(session: Session, url: String): boolean
