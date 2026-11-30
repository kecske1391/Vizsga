# Tables
## user
* Password
    * !Hash jelszótárolás!
* email
* full name
* phone number
* Age
* Username
* Profil_pictures
* LOCATION

## books
* id
* title
* author
* book language
* publication year
* price
* KIADOTT(boolean)
* FAVORITE(boolean)
* PICTURE

## user <-> user_action
* user_id 
* Action_TS 
* Action_Type
## Data_bank
* id
* card_last4
* szamlaszam
* balance
* user_id
## user <-> user_books <-> books
* user_id
* quantity
* book_id
## tags
* id
* genre
## books <-> book_tags <-> tags
* book_id
* tag_id
## 

// CAPS = még nincs jelen