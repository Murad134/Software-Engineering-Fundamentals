# When to Use PostgreSQL, MySQL, and MongoDB?

### 1. PostgreSQL
- **English:** Use when your application requires complex relationships, advanced SQL queries, strong data consistency, and reliable transactions.
- **বাংলা:** যখন অ্যাপ্লিকেশনে জটিল টেবিলের সম্পর্ক, উন্নত SQL Query, ডেটার সঠিকতা এবং নির্ভরযোগ্য Transaction প্রয়োজন হয়, তখন PostgreSQL ব্যবহার করা হয়।
- **Examples:** Banking Systems, Train Ticket Booking Systems, Financial Applications.

### 2. MySQL
- **English:** Use when your application needs a simple, reliable relational database for traditional web applications and e-commerce platforms.
- **বাংলা:** যখন সাধারণ Web Application, Website বা E-commerce Platform-এর জন্য সহজ ও নির্ভরযোগ্য Relational Database প্রয়োজন হয়, তখন MySQL ব্যবহার করা হয়।
- **Examples:** WordPress Websites, Blogs, Content Management Systems.

### 3. MongoDB
- **English:** Use when your application requires flexible schemas, document-based data storage, and frequently changing or nested data structures.
- **বাংলা:** যখন অ্যাপ্লিকেশনে Flexible Schema, Document-based Data Storage এবং পরিবর্তনশীল বা Nested Data Structure প্রয়োজন হয়, তখন MongoDB ব্যবহার করা হয়।
- **Examples:** Chat Applications, Real-time Messaging Systems, Content Management Systems.


# What is Flexible Schema?

## Definition

Flexible Schema means the database does not require every document to follow exactly the same structure. You can add, remove, or modify fields without requiring every document to have identical fields.

Flexible Schema বলতে বোঝায়, Database-এ প্রতিটি Document-এর Structure একই রকম হওয়া বাধ্যতামূলক নয়। প্রয়োজন অনুযায়ী নতুন Field যোগ করা, বাদ দেওয়া বা পরিবর্তন করা যায়।

## Example: MongoDB

Suppose you have a `users` collection in MongoDB.

### Document 1
```json
{
  "name": "Murad",
  "email": "murad@gmail.com"
}
```

### Document 2
```json
{
  "name": "Rahim",
  "email": "rahim@gmail.com",
  "age": 25,
  "address": "Dhaka"
}
```