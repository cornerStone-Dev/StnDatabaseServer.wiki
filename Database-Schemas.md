# Database Schemas

## Authentication Table

The authentication Table schema will contain:
* Auth id               :: INTEGER PRIMARY KEY
* User(e-mail address)  :: TEXT
* User(First Last Name) :: TEXT
* Hash of password      :: BLOB
* Access Level          :: INTEGER
* Session Cookie        :: BLOB
* Expiration            :: TBD

## WeeklyStats Table

The stats submission Table will contain:
* Stats id            :: INTEGER PRIMARY KEY
* Time of submission  :: TBD
* Auth id             :: INTEGER Relates to authentication Table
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
* Stats id        :: INTEGER

## Bible Studys Set Table

The Bible Studys Set Table will contain:
* bibleStudentName  :: TEXT
* bibleStudyDescrip :: TEXT
* bibleStudyPrayer  :: TEXT
* Stats id          :: INTEGER

A submission to the app(database)