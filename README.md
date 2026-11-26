# File Storage Service

Created by **Sindhuja**, this Spring Boot REST API stores uploaded files on the local filesystem and their metadata in MySQL. It provides endpoints to upload, list, download, and delete files.

## Technology

- Java 17
- Spring Boot 3.3.2
- Spring Web and Spring Data JPA
- MySQL
- Maven
- Lombok

## Requirements

- JDK 17 or newer
- Maven 3.6 or newer
- MySQL

## Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/sindhujak24/file-storage-service.git
   cd file-storage-service
   ```

2. Create the database:

   ```sql
   CREATE DATABASE filedb;
   ```

3. Configure the database and storage directory. The application reads `DB_USERNAME`, `DB_PASSWORD`, and `FILE_UPLOAD_DIR` from the environment. Defaults are `root`, an empty password, and the relative `uploads` directory.

   PowerShell example:

   ```powershell
   $env:DB_USERNAME = "root"
   $env:DB_PASSWORD = "<your-mysql-password>"
   $env:FILE_UPLOAD_DIR = "C:\data\file-storage"
   ```

4. Start the application:

   ```bash
   mvn spring-boot:run
   ```

The API listens on `http://localhost:8000`. Hibernate creates or updates the `file_metadata` table on startup.

## API

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/files/upload` | Upload a multipart `file` and provide an `owner` form field |
| `GET` | `/files/list` | List stored file metadata |
| `GET` | `/files/download/{id}` | Get the file name and generated download URL |
| `GET` | `/files/download-file/{id}` | Download the file content |
| `DELETE` | `/files/delete/{id}` | Delete the file and its metadata |

Upload example:

```bash
curl --request POST "http://localhost:8000/files/upload" \
  --form "file=@./document.pdf" \
  --form "owner=customer-1"
```

Uploaded file content is stored in the configured local directory. File metadata includes the name, path, size, content type, owner, and creation time.
