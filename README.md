# springboot-ipl-crud

# IPL Team CRUD (Spring Boot + Hibernate)

This is a simple CRUD project built using **Spring Boot**, **Hibernate (JPA)**, and **MySQL**.  
It manages IPL teams with basic operations: Create, Read, Update, Delete.

## Tech Stack
- Java 17
- Spring Boot
- Hibernate / JPA
- MySQL

## Endpoints
- `POST /teams` → Add new team
- `GET /teams` → Get all teams
- `GET /teams/{id}` → Get team by ID
- `PUT /update/{id}` → Update team
- `DELETE /delete/{id}` → Delete team

## Example JSON
```json
{
  "name": "Mumbai Indians",
  "trophies": 5,
  "captainName": "Rohit Sharma"
}
