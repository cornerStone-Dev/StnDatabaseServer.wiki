# Database Schemas

## Authentication Table

The authentication Table schema will contain:
* Auth id                 :: INTEGER PRIMARY KEY (8 bytes)
* Access Level            :: INTEGER
* Expiration              :: INTEGER
* Session Cookie          :: BLOB (18 bytes) Randomly Generated
* Hash of Password        :: BLOB (32 bytes)
* Password Salt           :: BLOB (16 bytes) Randomly Generated
* User(e-mail address)    :: TEXT
* User(First Last Name)   :: TEXT
* User(Security Question) :: TEXT ?
* User(Security Answer)   :: TEXT ?

NO INDEX REQUIRED

## WeeklyStats Table

The stats submission Table will contain:
* Stats id            :: INTEGER PRIMARY KEY (8 bytes)
* Time of submission  :: INTEGER
* Auth id             :: INTEGER Relates to Authentication Table
* activeContacts      :: INTEGER
* newContacts         :: INTEGER
* bibleStudiesSet     :: INTEGER
* bibleStudiesMet     :: INTEGER
* churchPossibilities :: INTEGER
* churchGuests        :: INTEGER

`CREATE INDEX IF NOT EXISTS TimeAuthIdx ON WeeklyStats(Time, Auth_id);`

## Church Guest Table

The Church Guest Table will contain:
* Cg id           :: INTEGER PRIMARY KEY (8 bytes)
* Stats id        :: INTEGER Relates to WeeklyStats Table
* churchGuestName :: TEXT
* description     :: TEXT

`CREATE INDEX IF NOT EXISTS Stat_idIdx ON ChurchGuests(Stat_id);`

## Bible Studys Set Table

The Bible Studys Set Table will contain:
* Bs id             :: INTEGER PRIMARY KEY (8 bytes)
* Stats id          :: INTEGER Relates to WeeklyStats Table
* bibleStudentName  :: TEXT
* bibleStudyDescrip :: TEXT
* bibleStudyPrayer  :: TEXT

`CREATE INDEX IF NOT EXISTS Stat_idIdx2 ON BibleStudies(Stat_id);`

A submission to the app(database)