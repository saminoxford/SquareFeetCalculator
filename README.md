# Mintz Construction Estimator

A full-stack residential framing material estimator built with Java,
Spring Boot, PostgreSQL, and React.

This application calculates material requirements for residential
wood-frame construction including:

-   Wall studs (16" OC)
-   Top and bottom plates
-   Cap plates
-   Floor joists
-   Subfloor plywood
-   Wall sheathing

The project evolved from a console-based Java application into a fully
containerized web system with database persistence.

------------------------------------------------------------------------

## Purpose

The Mintz Construction Estimator demonstrates:

-   Applied Java fundamentals
-   Clean layered architecture
-   PostgreSQL database integration
-   REST API design using Spring Boot
-   React frontend integration
-   Docker-based local development

It reflects a real-world domain implemented incrementally through
progressive architectural phases.

------------------------------------------------------------------------

## Architecture Overview

The system consists of three primary components:

### 1. PostgreSQL Database

-   Stores projects and room dimensions
-   Runs in its own Docker container
-   Uses a persistent volume for durability

### 2. Spring Boot Backend

-   Exposes REST API endpoints
-   Contains all framing calculation logic
-   Handles database interaction via repository layer
-   Serves the compiled React frontend

### 3. React Frontend

-   Provides project and room input forms
-   Displays calculated material estimates
-   Aggregates totals across rooms
-   Communicates with backend via REST API

### 4. CLI Mode (Optional)

-   Preserves the original console application
-   Connects to the same PostgreSQL database
-   Allows estimation via terminal interface

------------------------------------------------------------------------

## Technology Stack

Backend: - Java 17+ - Spring Boot - Spring Data JPA - PostgreSQL 16

Frontend: - React - Fetch API

Infrastructure: - Docker - Docker Compose

------------------------------------------------------------------------

## Data Model

### Projects

-   id
-   name
-   created_at

### Rooms

-   id
-   project_id (foreign key)
-   name
-   length
-   width
-   height

Material quantities are calculated dynamically from stored room
dimensions.

------------------------------------------------------------------------

## Framing Calculation Rules

Standard 16" on-center residential framing formulas are implemented:

  Component         Formula
  ----------------- --------------------------------------------
  Wall Studs        (linear_ft × 12 / 16) + 1, rounded up
  Plates            linear_ft × 3 (double top + single bottom)
  Cap Plate         Linear feet of exterior walls
  Floor Joists      (span × 12 / 16) + 1, rounded up
  Subfloor Sheets   area / 32, rounded up
  Sheathing         wall_area / 32, rounded up

All material counts use ceiling logic to ensure conservative estimates.

------------------------------------------------------------------------

## Running the Application

### Requirements

-   Docker
-   Docker Compose

### Start Services

Run:

    docker compose up --build

This launches:

-   PostgreSQL (port 5432)
-   Web application (http://localhost:8081)

### Access the Web UI

Open:

    http://localhost:8081

Create a project, add rooms, and view material estimates.

### Run CLI Mode

Execute:

    docker compose run --rm cli

This launches the console-based estimator connected to the same
database.

------------------------------------------------------------------------

## Environment Variables

The following environment variables are used:

-   DB_HOST
-   DB_PORT
-   DB_NAME
-   DB_USER
-   DB_PASSWORD

These are defined in docker-compose.yml for local development.

------------------------------------------------------------------------

## Project Structure

    root
     ├── docker-compose.yml
     ├── Dockerfile.cli
     ├── web/
     │   ├── Dockerfile
     │   ├── backend (Spring Boot)
     │   └── frontend (React)

Backend and frontend are bundled into a single deployable container.

------------------------------------------------------------------------

## Design Principles

-   Business logic lives in the backend only
-   CLI and Web share the same estimation engine
-   Database credentials injected via environment variables
-   Fully containerized for reproducible development

------------------------------------------------------------------------

## Future Enhancements

-   Rough openings (doors and windows)
-   Rim joist calculation
-   Cost estimation layer
-   Unit tests
-   CSV export
-   Cloud deployment

------------------------------------------------------------------------

## Project Philosophy

Build it like you would frame a wall.

Square the corners first. Then build up.

## Examples
<img width="1210" height="704" alt="image" src="https://github.com/user-attachments/assets/a9eae1dc-5cd8-45bc-afd1-51096a7f991a" />
<img width="1334" height="1220" alt="image" src="https://github.com/user-attachments/assets/45595827-9954-433b-9268-ab666e94d6d7" />

## Getting Started

Welcome to the VS Code Java world. Here is a guideline to help you get started to write Java code in Visual Studio Code.

## Folder Structure

The workspace contains two folders by default, where:

- `src`: the folder to maintain sources
- `lib`: the folder to maintain dependencies

Meanwhile, the compiled output files will be generated in the `bin` folder by default.

> If you want to customize the folder structure, open `.vscode/settings.json` and update the related settings there.

## Dependency Management

The `JAVA PROJECTS` view allows you to manage your dependencies. More details can be found [here](https://github.com/microsoft/vscode-java-dependency#manage-dependencies).


