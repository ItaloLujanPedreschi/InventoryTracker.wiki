# Postgres Database Schema

## users

|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|name|string|not null, indexed, unique|
|email|string|not null, indexed, unique|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|
|created_at|date|not null|
|updated_at|date|not null|
 * index on email, unique: true
 * index on session_token, unique: true

## businesses

|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed, foreign key|
|name|string|not null|
|description|text|
|created_at|date|not null|
|updated_at|date|not null|
 * user_id references users
 * index on user_id

## items

|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|business_id|integer|not null, indexed, foreign key|
|name|string|not null|
|description|text|
|quantity|integer|not null|
|created_at|date|not null|
|updated_at|date|not null|
 * business_id references businesses
 * index on business_id

## units

|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|item_id|integer|not null, indexed, foreign key|
|serial_number|string|
|notes|string|
|created_at|date|not null|
|updated_at|date|not null|
 * item_id references items
 * index on item_id