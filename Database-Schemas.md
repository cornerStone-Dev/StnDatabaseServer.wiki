# Database Schemas

## Authentication Table

The authentication Table schema will contain:
* User id               :: INTEGER
* User(e-mail address)  :: TEXT
* User(First Last Name) :: TEXT
* Hash of password      :: BLOB
* Access Level          :: INTEGER
* Session Cookie        :: BLOB
* Expiration            :: TBD

## Stats Submission Table

The stats submission Table will contain:
* Time of submission  :: TBD
* User id             :: INTEGER Relates to authentication Table
* activeContacts      :: INTEGER
* newContacts         :: INTEGER
* bibleStudiesSet     :: INTEGER
* bibleStudiesMet     :: INTEGER
* churchPossibilities :: INTEGER
* churchGuests        :: INTEGER

## Church Guest Table

The Church Guest Table will contain:
* churchGuestName :: TEXT
* description     :: TEXT

## Bible Studys Set Table

The Bible Studys Set Table will contain:
* bibleStudentName  :: TEXT
* bibleStudyDescrip :: TEXT
* bibleStudyPrayer  :: TEXT

A submission to the app(database)