# Database Schema

Database

Supabase PostgreSQL

---

# Table

profiles

Purpose

Store admin profile information.

Columns

id

uuid

Primary Key

email

text

full_name

text

avatar_url

text

bio

text

created_at

timestamp

updated_at

timestamp

---

# Table

projects

Purpose

Store all portfolio projects.

Columns

id

uuid

title

text

slug

text

category

text

short_description

text

overview

text

problem

text

research

text

process

text

solution

text

result

text

cover_image

text

featured

boolean

published

boolean

display_order

integer

created_at

timestamp

updated_at

timestamp

---

# Table

project_images

Purpose

Multiple images for each project.

Columns

id

uuid

project_id

uuid

image_url

text

alt

text

sort_order

integer

created_at

timestamp

---

# Table

messages

Purpose

Contact form submissions.

Columns

id

uuid

name

text

email

text

phone

text

company

text

subject

text

message

text

is_read

boolean

created_at

timestamp

---

# Table

settings

Purpose

Website settings.

Columns

id

uuid

site_title

text

site_description

text

logo

text

email

text

phone

text

location

text

behance

text

linkedin

text

facebook

text

instagram

text

cv_url

text

updated_at

timestamp

---

# Storage

Bucket

projects

Store

Project Covers

Gallery Images

Mockups

---

# Authentication

Supabase Auth

Email + Password

Admin only

---

# Security

Enable Row Level Security.

Anonymous users

Read only published projects.

Authenticated Admin

Full CRUD.