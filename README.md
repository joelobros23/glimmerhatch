# GlimmerHatch - 7HJ215C

**A collaborative canvas for weaving worlds, one Glimmer at a time.**

![GlimmerHatch Banner Image Placeholder](https://via.placeholder.com/1200x400/1e293b/dbeafe?text=GlimmerHatch+-+Where+Stories+Ignite)

## Table of Contents

*   [About the Project](#about-the-project)
    *   [What is GlimmerHatch?](#what-is-glimmerhatch)
    *   [The Vision](#the-vision)
    *   [Target Audience](#target-audience)
    *   [Technology Stack](#technology-stack)
*   [Key Features](#key-features)
    *   [Core Storytelling & World-building Tools](#core-storytelling--world-building-tools)
    *   [Collaboration & Community](#collaboration--community)
    *   [User Experience & Productivity](#user-experience--productivity)
*   [Project Status & Roadmap](#project-status--roadmap)
    *   [Current Status](#current-status)
    *   [Upcoming Milestones](#upcoming-milestones)
    *   [Long-Term Vision](#long-term-vision)
*   [Installation](#installation)
    *   [Prerequisites](#prerequisites)
    *   [Getting Started (Local Development)](#getting-started-local-development)
    *   [Environment Variables](#environment-variables)
    *   [Running the Application](#running-the-application)
    *   [Running Tests](#running-tests)
*   [Architectural Overview](#architectural-overview)
    *   [Core Architecture](#core-architecture)
    *   [Data Model Highlights](#data-model-highlights)
    *   [Real-time Communication](#real-time-communication)
    *   [Background Processing](#background-processing)
*   [Security Considerations](#security-considerations)
*   [Contributing](#contributing)
    *   [Code of Conduct](#code-of-conduct)
    *   [How to Contribute](#how-to-contribute)
    *   [Development Workflow](#development-workflow)
    *   [Testing Guidelines](#testing-guidelines)
    *   [Commit Message Conventions](#commit-message-conventions)
    *   [Pull Request Guidelines](#pull-request-guidelines)
*   [License](#license)
*   [Contact](#contact)
*   [Acknowledgments](#acknowledgments)

---

## About the Project

### What is GlimmerHatch?

**GlimmerHatch - 7HJ215C** is an ambitious, full-stack Ruby on Rails application designed to revolutionize collaborative storytelling and world-building. Imagine a boundless digital canvas where writers, game designers, role-playing enthusiasts, and creative minds can come together to construct intricate narratives, detailed universes, and living sagas. It's more than just a document editor; it's an integrated ecosystem for collaborative creation, where every character, location, event, and magical artifact can be meticulously crafted and interwoven into a grand tapestry.

At its core, GlimmerHatch addresses the often solitary and fragmented nature of creative writing and world-building. It aims to eliminate creative blocks by fostering interaction, providing structured frameworks for complex ideas, and preserving the rich history of a evolving narrative.

### The Vision

Our vision for GlimmerHatch is to become the definitive platform for collaborative narrative architecture. We envision a vibrant community where:

*   **Stories are not just written, but woven:** Users contribute 'Glimmers' – small, impactful story fragments, ideas, or prompts – that serve as sparks for larger narratives.
*   **Worlds are not just imagined, but constructed:** Comprehensive tools allow for the creation and linking of characters, locations, lore articles, timelines, and more, all within a unified context.
*   **Collaboration is seamless and empowering:** Real-time editing, robust version control, and intuitive team management features ensure that multiple creators can work together harmoniously, preserving individual contributions while advancing the collective vision.
*   **Creativity is unbound:** By providing structure where needed and freedom where desired, GlimmerHatch empowers users to explore endless narrative possibilities, from epic fantasy sagas to intricate sci-fi universes, historical fiction, or even interactive choose-your-own-adventure tales.

Ultimately, GlimmerHatch seeks to ignite the collective imagination, fostering an environment where ideas can truly hatch and glimmer into magnificent realities.

### Target Audience

GlimmerHatch is built for:

*   **Aspiring Authors & Novelists:** To collaboratively draft, outline, and write their next masterpiece.
*   **Role-Playing Game (RPG) Dungeon Masters & Players:** To build campaigns, lore, character backstories, and manage ongoing narratives.
*   **World-Builders & Lore Keepers:** Dedicated individuals or groups focused on constructing complex fictional universes.
*   **Creative Writing Groups & Workshops:** A dynamic platform for shared exercises, feedback, and co-authored projects.
*   **Educators & Students:** For collaborative writing assignments, historical simulations, or interactive learning experiences.
*   **Any Creative Individual:** Who dreams of building something bigger than themselves, alongside others.

### Technology Stack

GlimmerHatch stands on the shoulders of robust, modern, and developer-friendly technologies:

*   **Backend:** **Ruby on Rails 7.x**
    *   _Why Rails?_ Known for its convention-over-configuration philosophy, productivity, and a vast ecosystem of gems. Rails 7 brings exciting features like Turbo and Stimulus out of the box, enhancing the real-time capabilities and developer experience.
*   **Database:** **PostgreSQL**
    *   _Why PostgreSQL?_ A powerful, open-source, object-relational database known for its reliability, feature robustness, and strong support for complex data types and indexing, ideal for the intricate relationships in world-building.
*   **Frontend (Reactive & Dynamic UI):** **StimulusJS with Turbo**
    *   _Why Stimulus/Turbo?_ These Hotwire technologies from Basecamp provide a modern, reactive frontend experience with minimal JavaScript. Turbo drives fast page navigations and partial updates, while Stimulus allows us to add targeted JavaScript behaviors where needed, keeping the frontend lean and efficient.
*   **Styling:** **TailwindCSS**
    *   _Why TailwindCSS?_ A utility-first CSS framework that enables rapid UI development, highly customizable designs, and consistency across the application without writing custom CSS from scratch for every component.
*   **Real-time Communication:** **ActionCable**
    *   _Why ActionCable?_ Rails' built-in WebSocket framework, perfectly integrated to handle the real-time collaborative editing and notification features central to GlimmerHatch.
*   **Background Jobs:** **Sidekiq (with Redis)**
    *   _Why Sidekiq?_ For processing asynchronous tasks like email notifications, complex data migrations, or analytical tasks without blocking the main web process, ensuring a smooth user experience.
*   **Testing:** **RSpec**
    *   _Why RSpec?_ The de-facto standard for behavior-driven development (BDD) in Ruby, providing a clear, expressive syntax for writing comprehensive tests.
*   **Authentication & Authorization:** **Devise & Pundit**
    *   _Why Devise & Pundit?_ Devise provides a full-featured authentication solution, while Pundit offers a simple, object-oriented way to manage authorization policies, ensuring secure access control.

## Key Features

GlimmerHatch is packed with features designed to facilitate creative collaboration and systematic world-building:

### Core Storytelling & World-building Tools

*   **Dynamic Collaborative Story Editor:**
    *   Real-time (or near real-time) co-editing using rich text, allowing multiple users to work on the same narrative document simultaneously.
    *   Robust version history and diff views, enabling users to track changes, compare versions, and revert to previous states effortlessly.
    *   Support for embedded images, links, and various formatting options to enrich story content.
*   **Integrated World-Building Hub (The Atlas):**
    *   **Character Profiles:** Create detailed profiles with custom attributes (e.g., age, species, personality traits, relationships, images, backstories). Link characters to stories and locations.
    *   **Location Descriptions:** Define geographical areas, cities, buildings, or even abstract places. Include maps (via embedded tools or image uploads), historical data, and environmental details.
    *   **Lore Articles:** Document specific aspects of your world – magic systems, historical events, religions, political structures, organizations, or cultural norms.
    *   **Item & Artifact Catalog:** Log important items, their properties, history, and significance within the narrative.
    *   **Interactive Timelines:** Visualize historical events, character lifespans, and narrative arcs on a dynamic timeline, allowing for easy chronological organization and understanding.
*   **"Glimmer" Snippets:**
    *   Micro-story fragments, prompts, ideas, or character quirks that can be individually contributed.
    *   Users can "hatch" Glimmers into full-fledged stories or weave them into existing narratives, fostering spontaneous creativity.
    *   Tagging and categorization for easy discovery and inspiration.
*   **Narrative Threading & Branching:**
    *   Ability to create branching storylines and "choose-your-own-adventure" style narratives, enabling interactive experiences.
    *   Visual representation of narrative paths to help manage complexity.

### Collaboration & Community

*   **Project Management & Teams:**
    *   Create private or public projects for specific stories or worlds.
    *   Invite collaborators with different roles (e.g., editor, viewer, admin) to manage access and permissions.
    *   Project dashboards to overview activity, progress, and pending tasks.
*   **User Profiles & Following:**
    *   Personalized profiles showcasing user contributions, projects, and creative portfolio.
    *   Follow other creators to stay updated on their public projects and Glimmer contributions.
*   **Discussions & Comments:**
    *   Inline commenting on stories and world-building elements for targeted feedback and debate.
    *   General project discussion forums for broader conversations.
*   **Real-time Notifications:**
    *   Instant alerts for mentions, new comments, project updates, or changes to shared documents.

### User Experience & Productivity

*   **Intuitive & Responsive UI:** Designed with TailwindCSS and StimulusJS for a clean, fast, and adaptable experience across devices.
*   **Powerful Search & Discovery:** Comprehensive search functionality to find stories, characters, locations, glimmers, and collaborators.
*   **Markdown Support:** For quick formatting within the rich text editor.
*   **Drag-and-Drop Organization:** Effortlessly rearrange elements within a story or world-building section.
*   **Dark Mode:** A comfortable viewing option for prolonged creative sessions.
*   **Export Options:** Export stories or world-building data into common formats (e.g., PDF, JSON, Markdown).

## Project Status & Roadmap

### Current Status

GlimmerHatch is currently in active development, transitioning from an initial proof-of-concept (MVP) phase into a robust **Alpha stage**. The core infrastructure is established, and foundational features like user authentication, basic story creation, and some world-building elements are functional. We are rigorously testing, refining the user experience, and expanding core features.

### Upcoming Milestones

1.  **Phase 1 (Alpha Refinement):**
    *   Complete implementation of the collaborative story editor with robust version control.
    *   Full suite of World-Building Atlas tools (Characters, Locations, Lore).
    *   Enhanced project management and permissioning.
    *   Comprehensive test coverage for all core features.
    *   Initial UI/UX polish based on early feedback.
2.  **Phase 2 (Beta Launch):**
    *   Introduction of "Glimmer" snippet functionality and integration into stories.
    *   Real-time presence indicators in the editor.
    *   Advanced search and discovery features.
    *   Community features: user profiles, following, robust notification system.
    *   Performance optimizations and scalability improvements.
3.  **Phase 3 (Public Release Candidate):**
    *   Interactive timelines and narrative branching tools.
    *   AI-powered writing aids (e.g., idea generation, grammar suggestions - opt-in).
    *   Theming options and further customization.
    *   Accessibility enhancements.
    *   Comprehensive documentation for users and developers.

### Long-Term Vision

Our long-term vision includes native mobile applications, robust API for third-party integrations, advanced visualization tools for complex worlds, and potentially even direct integration with publishing platforms. The possibilities are as limitless as the stories waiting to be told.

## Installation

This section will guide you through setting up GlimmerHatch for local development.

### Prerequisites

Before you begin, ensure you have the following installed on your system:

*   **Ruby:** Version 3.2.x or higher (check `ruby -v`)
    *   We recommend using a Ruby version manager like `rbenv` or `RVM`.
*   **Bundler:** Ruby's dependency manager (`gem install bundler`)
*   **Rails:** Version 7.x or higher (`gem install rails`)
*   **PostgreSQL:** Version 12.x or higher
    *   Ensure your PostgreSQL server is running and you have appropriate user credentials.
*   **Node.js:** Version 18.x or higher (check `node -v`)
    *   Required for JavaScript compilation via `esbuild`.
*   **Yarn:** Version 1.x or higher (check `yarn -v`)
    *   Used for managing JavaScript dependencies.
*   **Redis:** Version 6.x or higher
    *   Required for Sidekiq (background jobs) and ActionCable (WebSockets).

### Getting Started (Local Development)

1.  **Clone the repository:**

    ```bash
    git clone https://github.com/your-username/GlimmerHatch-7HJ215C.git
    cd GlimmerHatch-7HJ215C
    ```

2.  **Install Ruby dependencies:**

    ```bash
    bundle install
    ```

3.  **Install JavaScript dependencies:**

    ```bash
    yarn install
    ```

4.  **Database Setup:**
    *   Create a database user for GlimmerHatch (if you don't use your default system user).
    *   Copy the example database configuration and edit it to match your PostgreSQL setup:
        ```bash
        cp config/database.yml.example config/database.yml
        # Open config/database.yml and adjust 'username', 'password', 'host' if necessary.
        ```
    *   Create the database:
        ```bash
        rails db:create
        ```
    *   Run migrations to set up the database schema:
        ```bash
        rails db:migrate
        ```
    *   (Optional) Seed the database with initial data (e.g., a default admin user, demo content):
        ```bash
        rails db:seed
        ```

### Environment Variables

GlimmerHatch uses environment variables for sensitive configurations and external service keys.

1.  **Copy the example environment file:**

    ```bash
    cp .env.example .env
    ```

2.  **Edit the `.env` file:**
    *   **`RAILS_MASTER_KEY`**: This key encrypts your `config/credentials.yml.enc`. You can generate one with `EDITOR="code --wait" rails credentials:edit`. Copy the key from the generated file into your `.env`.
    *   **`DATABASE_URL`**: (Optional, if not configured in `database.yml`) e.g., `postgres://user:password@host:port/glimmerhatch_development`
    *   **`REDIS_URL`**: e.g., `redis://localhost:6379/0` (for development)
    *   **SMTP Configuration**: If you want to send emails (e.g., for user sign-up confirmations, password resets), configure your SMTP server details:
        *   `SMTP_ADDRESS`
        *   `SMTP_PORT`
        *   `SMTP_USERNAME`
        *   `SMTP_PASSWORD`
        *   `SMTP_DOMAIN`
        *   `DEFAULT_FROM_EMAIL`
    *   **Other API Keys**: As the project evolves, there might be other API keys for external services. Ensure these are securely stored in your `.env` file and *never* committed to version control.

    **Remember**: The `.env` file is ignored by Git, ensuring your sensitive credentials are not accidentally pushed to a public repository.

### Running the Application

1.  **Start the Rails server:**

    ```bash
    rails s
    ```

2.  **Start the JavaScript build process (for `esbuild`):**

    ```bash
    bin/dev
    ```
    This command typically starts `rails s` and `bin/rails darts:watch` (which watches and rebuilds JavaScript/CSS assets) concurrently using `foreman` or a similar tool. If you encounter issues, you might need to run these separately in different terminal tabs:
    *   `rails s`
    *   `yarn build --watch` (or `bin/rails darts:watch` if you're using `dartsass-rails` and `esbuild-rails` default setup)

3.  **Start the Sidekiq worker (for background jobs):**

    ```bash
    bundle exec sidekiq -C config/sidekiq.yml
    ```
    Ensure your Redis server is running before starting Sidekiq.

4.  **Access the application:**
    Open your web browser and navigate to `http://localhost:3000`.

### Running Tests

It's crucial to run tests to ensure everything is working as expected and to verify any changes you make.

```bash
bundle exec rspec
```

To run specific tests:

```bash
bundle exec rspec spec/models/story_spec.rb
```

## Architectural Overview

GlimmerHatch leverages the strengths of the Rails ecosystem to build a scalable and maintainable application.

### Core Architecture

*   **MVC Pattern:** Adheres to the classic Model-View-Controller pattern, ensuring a clear separation of concerns.
    *   **Models:** Represent the core data structures (e.g., `User`, `Story`, `Character`, `Location`, `Glimmer`) and encapsulate business logic.
    *   **Views:** Handle the presentation layer, rendered using ERB templates and styled with TailwindCSS.
    *   **Controllers:** Manage incoming requests, interact with models, and prepare data for views.
*   **Service Objects:** Complex business logic that doesn't cleanly fit into a single model is extracted into dedicated service objects (e.g., `StoryCreator`, `CollaborationManager`). This keeps controllers thin and models focused on their data.
*   **Form Objects:** For handling complex forms involving multiple models or custom validations, form objects provide a cleaner abstraction over direct model manipulation.
*   **Decorators (e.g., `Draper`):** Enhance the presentation logic of models in views, keeping views cleaner and preventing fat models.

### Data Model Highlights

The PostgreSQL database is designed with strong relationships to reflect the interconnected nature of stories and worlds:

*   **`User`**: Manages authentication, profiles, and ownership.
*   **`Project`**: The central container for a collaborative endeavor, owned by a user or team.
*   **`Story`**: The core narrative document, belonging to a `Project`.
*   **`Character`**, **`Location`**, **`LoreArticle`**, **`Item`**: Polymorphic `WorldElement` models, all belonging to a `Project` and linkable to `Story` content.
*   **`Glimmer`**: Small, reusable idea fragments.
*   **`Collaboration`**: Defines user roles and permissions within a `Project`.
*   **`Version`**: Tracks changes to `Story` and `WorldElement` content.

### Real-time Communication

*   **ActionCable:** Utilized for real-time features like:
    *   **Collaborative Editing:** Pushing document changes to all active users in a story.
    *   **Notifications:** Delivering instant updates on new comments, mentions, or project activity.
    *   **Presence Indicators:** Showing which users are currently viewing or editing a specific resource.

### Background Processing

*   **Sidekiq (with Redis):** Handles asynchronous tasks to improve application responsiveness:
    *   Sending email notifications (e.g., password resets, collaboration invitations).
    *   Generating complex reports or data exports.
    *   Processing image uploads and resizing.
    *   Performing periodic data cleanups or maintenance tasks.

## Security Considerations

Security is paramount for GlimmerHatch, especially given its collaborative nature. We follow best practices to protect user data and ensure the integrity of creative work:

*   **Authentication & Authorization:** Devise provides robust authentication (password hashing, session management), while Pundit enforces fine-grained authorization policies for every resource (e.g., only project members can edit stories, only owners can delete projects).
*   **SQL Injection Prevention:** Rails' ActiveRecord ORM inherently prevents most SQL injection attacks through parameterization.
*   **Cross-Site Scripting (XSS) Prevention:** Rails automatically escapes content rendered in views, mitigating XSS risks. For user-generated rich text content, we employ sanitization libraries to whitelist safe HTML tags and attributes.
*   **Cross-Site Request Forgery (CSRF) Protection:** Rails' built-in `protect_from_forgery` mechanism defends against CSRF attacks.
*   **Sensitive Data Handling:** Environment variables (`.env`) for API keys and database credentials, and Rails' `credentials.yml.enc` for other sensitive configurations, ensure sensitive data is not committed to version control.
*   **Rate Limiting:** (Future implementation) To prevent abuse and brute-force attacks on endpoints like login and registration.
*   **Regular Dependency Updates:** Keeping Ruby gems and JavaScript packages updated helps mitigate vulnerabilities found in third-party libraries.

## Contributing

We believe GlimmerHatch will be a truly magnificent tool, and we welcome contributions from the community! Whether you're fixing bugs, adding new features, improving documentation, or just providing feedback, your input is invaluable.

### Code of Conduct

Please note that this project is released with a [Contributor Code of Conduct](CODE_OF_CONDUCT.md). By participating in this project, you agree to abide by its terms. We strive to create an inclusive and welcoming environment for everyone.

### How to Contribute

There are many ways to contribute to GlimmerHatch:

1.  **Report Bugs:** If you find a bug, please open an issue on GitHub. Provide a clear and concise description, steps to reproduce the bug, expected behavior, and actual behavior. Include screenshots or error messages if possible.
2.  **Suggest Enhancements:** Have an idea for a new feature or an improvement to an existing one? Open an issue on GitHub to discuss your proposal. Describe the feature, its use cases, and how it would benefit GlimmerHatch users.
3.  **Improve Documentation:** Good documentation is vital. If you find areas that are unclear, incorrect, or missing, please consider submitting a pull request to improve them.
4.  **Write Code:** This is where the magic happens! If you're a developer, you can contribute by implementing new features, fixing bugs, or refactoring existing code.

### Development Workflow

1.  **Fork the Repository:** Start by forking the GlimmerHatch repository to your GitHub account.
2.  **Clone Your Fork:**
    ```bash
    git clone https://github.com/your-username/GlimmerHatch-7HJ215C.git
    cd GlimmerHatch-7HJ215C
    ```
3.  **Add Upstream Remote:** This allows you to fetch changes from the original GlimmerHatch repository.
    ```bash
    git remote add upstream https://github.com/GlimmerHatch-Org/GlimmerHatch-7HJ215C.git # Replace GlimmerHatch-Org with the actual organization/user name
    ```
4.  **Create a New Branch:** Always work on a new branch for your feature or bug fix.
    ```bash
    git checkout -b feature/your-awesome-feature-name # For new features
    git checkout -b bugfix/fix-that-nasty-bug # For bug fixes
    ```
5.  **Develop Your Changes:** Make your modifications, write tests, and ensure your code adheres to the project's style guidelines.
6.  **Run Tests:** Before committing, always run the test suite to ensure your changes haven't introduced regressions.
    ```bash
    bundle exec rspec
    ```
7.  **Commit Your Changes:** Write clear and descriptive commit messages.
8.  **Push to Your Fork:**
    ```bash
    git push origin feature/your-awesome-feature-name
    ```
9.  **Create a Pull Request:** Go to your forked repository on GitHub and create a new Pull Request targeting the `main` branch of the original GlimmerHatch repository.

### Testing Guidelines

*   **Write Tests for New Features:** Every new feature should come with corresponding tests (unit, integration, or feature tests using RSpec).
*   **Bug Fixes Require Regression Tests:** If you're fixing a bug, add a test that specifically reproduces the bug and then passes once your fix is applied. This ensures the bug doesn't resurface.
*   **Aim for High Coverage:** While 100% coverage isn't always practical, strive for comprehensive test coverage, especially for critical paths and business logic.
*   **Keep Tests Fast and Isolated:** Tests should run quickly and independently of each other. Use factories (like FactoryBot) to set up test data efficiently.

### Commit Message Conventions

We encourage the use of [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) to maintain a clean and informative commit history. This helps with automatic changelog generation and understanding the nature of changes at a glance.

**Format:** `<type>(<scope>): <description>`

*   **`type`**: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`
*   **`scope`**: Optional, but recommended. Describes the part of the codebase affected (e.g., `editor`, `auth`, `users`, `atlas`, `glimmers`).
*   **`description`**: A concise, imperative description of the change.

**Examples:**

*   `feat(editor): Implement real-time collaborative editing`
*   `fix(auth): Correct password reset redirect logic`
*   `docs(installation): Add prerequisites for Node.js and Yarn`
*   `refactor(stories): Extract story creation into service object`
*   `chore(deps): Update Rails to 7.1.3`

### Pull Request Guidelines

*   **Clear Title:** Your PR title should be descriptive and follow the Conventional Commits format if possible.
*   **Detailed Description:** Explain the problem your PR solves, how you solved it, and any potential side effects. Reference relevant issues (`Closes #123`, `Fixes #456`).
*   **Screenshots/GIFs:** For UI changes, include screenshots or GIFs to help reviewers visualize the changes.
*   **Pass Tests:** Ensure all tests pass before submitting your PR.
*   **Address Feedback:** Be responsive to feedback from reviewers and be prepared to iterate on your changes.
*   **Squash Commits (Optional but Recommended):** For clean history, you might be asked to squash your commits into a single logical commit before merging.

## License

GlimmerHatch - 7HJ215C is released under the **MIT License**. See the [LICENSE](LICENSE) file for more details.

## Contact

Have questions, feedback, or just want to chat about GlimmerHatch?

*   **Project Maintainers:** [Your Name/Team Name]
*   **Email:** glimmerhatch.support@example.com (placeholder)
*   **GitHub Issues:** [https://github.com/GlimmerHatch-Org/GlimmerHatch-7HJ215C/issues](https://github.com/GlimmerHatch-Org/GlimmerHatch-7HJ215C/issues) (placeholder)
*   **Discord/Community Forum:** (To be established)

We're excited to hear from you and build this incredible platform together!

## Acknowledgments

*   The Ruby on Rails core team and community for creating such an amazing framework.
*   The developers of StimulusJS, Turbo, and TailwindCSS for modernizing web development.
*   Every open-source contributor whose libraries and tools make projects like GlimmerHatch possible.
*   Our early testers and design collaborators for their invaluable insights and encouragement.
*   Special thanks to the tireless dreamers and storytellers who inspire us to build platforms for their boundless imaginations.