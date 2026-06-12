# Poe1# Quick Chat Application – POE Part 2

A Java console-based messaging system with user authentication, message sending/storing, persistent JSON storage, and comprehensive JUnit 5 unit tests.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation & Setup](#installation--setup)
- [Running the Application](#running-the-application)
- [Running the Unit Tests](#running-the-unit-tests)
- [Test Data (Specification)](#test-data-specification)
- [Unit Test Descriptions](#unit-test-descriptions)
- [How It Works](#how-it-works)
- [Class Details](#class-details)
- [Troubleshooting](#troubleshooting)
- [License](#license)

---

## Overview

This application simulates a simple chat system where a user must first register and log in. Once logged in, the user can compose a message, choose to send it immediately, store it for later, or discard it. Stored messages are saved to a JSON file and reloaded when the program restarts. The program also tracks statistics (total sent messages, stored messages, longest stored message) and provides unit tests covering all required functionality as per the assignment specification.

---

## Features

| Feature | Description |
|---------|-------------|
| **User Registration** | Validates username (must contain `_` and ≤5 characters), password (≥8 chars, one uppercase, one digit, one special character), and South African cell number (`+27...` or `0...`). |
| **User Login** | Checks stored credentials. |
| **Message Composition** | User enters recipient's cell number and message text. |
| **Send / Store / Discard** | After composing, user chooses action via menu (1=Send, 2=Discard, 3=Store). |
| **Unique Message ID** | Each message gets a random 10-digit ID. |
| **Message Hash** | Generated as `firstTwoID : messageNumber : firstWord + lastWord` (uppercase). |
| **Persistent Storage** | Stored messages appended to `stored_messages.json` in JSON format. |
| **Reload on Startup** | Loads previously stored messages from JSON file. |
| **Statistics** | Shows total messages sent, stored messages count, sender/recipient list, and the longest stored message. |
| **JUnit 5 Tests** | Covers sent messages array, longest message, search by recipient, delete by hash, and report generation. |

---

## Project Structure
