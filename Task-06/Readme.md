# Melofi Backend Setup Guide

This document provides step-by-step instructions to set up the backend for Melofi (a Spotify clone) using MySQL and Python.

## Prerequisites

Ensure the following are installed on your system:

* MySQL Server
* Python 3.x
* pip
* Database Setup

### Step 1: Login to MySQL
mysql -u root -p


Enter your MySQL root password when prompted.

### Step 2: Create Database
CREATE DATABASE melofi;

### Step 3: Create User
CREATE USER 'appuser'@'localhost' IDENTIFIED BY 'Melofi@123';

### Step 4: Grant Privileges
GRANT ALL PRIVILEGES ON melofi.* TO 'appuser'@'localhost';

### Step 5: Apply Changes
FLUSH PRIVILEGES;

### Step 6: Select Database
USE melofi;

Table Creation
Users Table
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL
);

Playlists Table
CREATE TABLE playlists (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    name VARCHAR(255) NOT NULL
);

Playlist Songs Table
CREATE TABLE playlist_songs (
    id INT AUTO_INCREMENT PRIMARY KEY,
    playlist_id INT NOT NULL,
    title VARCHAR(255),
    artist VARCHAR(255),
    image VARCHAR(500),
    song_url VARCHAR(500)
);

Python Environment Setup
Step 1: Create Virtual Environment
python3 -m venv venv

Step 2: Activate Virtual Environment
source venv/bin/activate

Running the Backend

Once the virtual environment is activated, run:

python app.py


The backend server should now be running successfully.

* Workflow Summary
* Set up MySQL database and user
* Create required tables
* Set up Python virtual environment
* Start the backend server
