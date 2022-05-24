![Debonairbnb (1)](https://user-images.githubusercontent.com/97479364/169921429-3e6def73-ceef-4daa-b671-37fbc84a6e73.png)
### Table users 
{
  id int [pk, increment],
  firstName varchar,
  lastname varchar,
  userName varchar,
  email varchar,
  hashedPassword varchar,
  bio varchar
}

### Table estates 
{
  id int [pk, increment],
  ownerId int,
  title varchar,
  description varchar,
  type varchar,
  address varchar,
  city varchar,
  state varchar,
  zipcode int,
  nightlyRate int
}

### Table critiques 
{
  id int [pk, increment],
  userId int,
  estateId int,
  rating int,
  comment varchar
}

### Table charters 
{
  id int [pk, increment],
  estateId int,
  userId int,
  guestNum int,
  startDate date,
  endDate date
}

### Table estateImages 
{
  id int [pk, increment],
  estateId int,
  url varchar,
  title varchar
}

### Table favoritedEstates 
{
  id int [pk, increment],
  userId int,
  estateId int
}

### Table relationships

Ref: "estates"."id" < "estateImages"."estateId"

Ref: "users"."id" < "estates"."ownerId"

Ref: "estates"."id" < "charters"."estateId"

Ref: "users"."id" < "charters"."userId"

Ref: "users"."id" < "favoritedEstates"."userId"

Ref: "estates"."id" < "favoritedEstates"."estateId"

Ref: "users"."id" < "critiques"."userId"

Ref: "estates"."id" < "critiques"."estateId"