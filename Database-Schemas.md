# Database Schemas

## Authentication Database

The authentication database schema will contain:
* User id               :: INTEGER
* User(e-mail address)  :: TEXT
* User(First Last Name) :: TEXT
* Hash of password      :: BLOB
* Access Level          :: INTEGER
* Session Cookie        :: BLOB
* Expiration            :: TBD

## Stats Submission Database

The stats submission database will contain:
* Time of submission    :: TBD
* User id               :: INTEGER
* activeContacts        :: INTEGER
* newContacts        :: INTEGER
* bibleStudiesSet        :: INTEGER
* bibleStudiesMet       :: INTEGER
* churchPossibilities        :: INTEGER
* churchGuests        :: INTEGER

## Church Guest Database

The Church Guest Database will contain:
* churchGuestName :: TEXT
* description     :: TEXT

## Bible Studys Set Database

The Bible Studys Set Database will contain:
* bibleStudentName  :: TEXT
* bibleStudyDescrip :: TEXT
* bibleStudyPrayer  :: TEXT

A submission to the app(database)