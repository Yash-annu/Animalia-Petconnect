# Database Design

## Entity 1: User

### Fields

* id
* full_name
* email
* password
* phone_number
* city
* state
* profile_picture
* bio
* date_joined
* is_verified


---

## Entity 2: Pet

### Fields

* id
* owner (Foreign Key → User)
* name
* species
* breed
* gender
* age
* color
* weight
* vaccination_status
* health_status
* description
* location
* adoption_status
* created_at
* updated_at


---

## Entity 3: AdoptionRequest

### Fields

* id
* pet (Foreign Key → Pet)
* requester (Foreign Key → User)
* message
* status
* created_at
* updated_at

### Status Values

* Pending
* Approved
* Rejected
* Cancelled


---

# Entity Relationships

User (1) -------- (Many) Pet

User (1) -------- (Many) AdoptionRequest

Pet (1) -------- (Many) AdoptionRequest

## Relationship Summary

* One User can own multiple Pets.
* One User can create multiple Adoption Requests.
* One Pet can receive multiple Adoption Requests.
