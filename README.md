# bookcatalog

------
   The server generated these startup warnings when booting
   2026-12-10T07:57:19.821+00:00: Using the XFS filesystem is strongly recommended with the WiredTiger storage engine. See http://dochub.mongodb.org/core/prodnotes-filesystem
   2026-12-10T07:57:19.980+00:00: Access control is not enabled for the database. Read and write access to data and configuration is unrestricted.14.3
   2026-12-10T07:57:19.981+00:00: For customers running the current memory allocator, we suggest changing the contents of the following sysfsFileps://www.mongodb.com/docs/mongodb-shell/
   2026-12-10T07:57:19.981+00:00: For customers running the current memory allocator, we suggest changing the contents of the following sysfsFile
   2026-12-10T07:57:19.981+00:00: We suggest setting the contents of sysfsFile to 0.
   2026-12-10T07:57:19.981+00:00: We suggest setting swappiness to 0 or 1, as swapping can cause performance problems.
------

library> db.books.insertMany([
|   { title: "Преступление и наказание", author: "Фёдор Достоевский", year: 1866, rating: 9.2, price: 499, tags: ["роман", "классика"] },ил Булгаков",
|   { title: "Герой нашего времени", author: "Михаил Лермонтов", year: 1840, rating: 8.5, price: 429, tags: ["роман", "классика"] },9.0,
|   { title: "Война и мир", author: "Лев Толстой", year: 1869, rating: 8.8, price: 799 },
|   { title: "Мёртвые души", author: "Николай Гоголь", year: 1842, rating: 8.2, price: 399, tags: ["поэма", "классика"] },})
|   { title: "Цветы для Элджернона", author: "Дэниел Киз", year: 1959, rating: 9.1, price: 549, tags: ["фантастика"] }
| ])knowledged: true,
{ insertedId: ObjectId('6b1a60940c94ade3f8405b42')
  acknowledged: true,
  insertedIds: {
    '0': ObjectId('6b1a60a10c94ade3f8405b43'),
    '1': ObjectId('6b1a60a10c94ade3f8405b44'),
    '2': ObjectId('6b1a60a10c94ade3f8405b45'),
    '3': ObjectId('6b1a60a10c94ade3f8405b46'),
    '4': ObjectId('6b1a60a10c94ade3f8405b47')
  }
}
library> db.books.find({ author: { $regex: /^Михаил\b/ } })
10
library> db.books.find({ price: { $gte: 400, $lte: 600 } })
[
  {
    _id: ObjectId('6b1a5e24ec7175be2506f4d6'),
    title: 'Мастер и маргарита',
    author: 'Michail bulgakov',
    year: 1967,
    rating: 9,
    price: 549,
    tags: [ 'romance', 'mistika', 'хит' ]
  },
  {
    _id: ObjectId('6b1a5ebfeac26afb96556b74'),
    title: 'Мастер и маргарита',
    author: 'Michail bulgakov',
    year: 1967,
    rating: 9,
    price: 549,
    tags: [ 'romance', 'mistika', 'хит' ]
  },
  {
    _id: ObjectId('6b1a5f6febd569440dcf1ea3'),
    title: 'Мастер и Маргарита',
    author: 'Михаил Булгаков',
    year: 1967,
    rating: 9,
    price: 549,
    tags: [ 'роман', 'мистика', 'хит' ]
  },
  {
    _id: ObjectId('6b1a5f7bebd569440dcf1ea4'),
    title: 'Мастер и Маргарита',
    author: 'Михаил Булгаков',
    year: 1967,
    rating: 9,
    price: 549,
    tags: [ 'роман', 'мистика', 'хит' ]
  },
  {
    _id: ObjectId('6b1a60940c94ade3f8405b42'),
    title: 'Мастер и Маргарита',
    author: 'Михаил Булгаков',
    year: 1967,
    rating: 9,
    price: 549,
    tags: [ 'роман', 'мистика' ]
  },
  {
    _id: ObjectId('6b1a60a10c94ade3f8405b43'),
    title: 'Преступление и наказание',
    author: 'Фёдор Достоевский',
    year: 1866,
    rating: 9.2,
    price: 499,
    tags: [ 'роман', 'классика' ]
  },
  {
    _id: ObjectId('6b1a60a10c94ade3f8405b44'),
    title: 'Герой нашего времени',
    author: 'Михаил Лермонтов',
    year: 1840,
    rating: 8.5,
    price: 429,
    tags: [ 'роман', 'классика' ]
  },
  {
    _id: ObjectId('6b1a60a10c94ade3f8405b47'),
    title: 'Цветы для Элджернона',
    author: 'Дэниел Киз',
    year: 1959,
    rating: 9.1,
    price: 549,
    tags: [ 'фантастика' ]
  }
]
library> db.books.find({}, { title: 1, year: 1, _id: 0 }).sort({ year: 1 }).limit(2)
[
  { title: 'Герой нашего времени', year: 1840 },
  { title: 'Мёртвые души', year: 1842 }
]
library> db.books.updateMany({ rating: { $gte: 8.5 } }, { $push: { tags: "хит" } })
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 9,
  modifiedCount: 9,
  upsertedCount: 0
}
library> db.books.updateMany({}, { $mul: { price: 1.1 } })
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 10,
  modifiedCount: 10,
  upsertedCount: 0
}
library>
[
  { title: 'Мастер и маргарита' },
  { title: 'Мастер и маргарита' },
  { title: 'Мастер и Маргарита' },
  { title: 'Мастер и Маргарита' },
  { title: 'Мастер и Маргарита' },
  { title: 'Цветы для Элджернона' }
library>



