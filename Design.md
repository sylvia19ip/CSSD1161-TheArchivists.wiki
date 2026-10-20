
# Design

## User Stories & Acceptance

### Context
This document is a completed "Lab 2 - Team Requirements Packet" for a project team named "The Archivists". It outlines the design process and user requirements for a manga/manhwa reading app, detailing user pain points—such as inefficient UI, bad genre categorization, and lost reading progress—and proposing a list-style interface with advanced filtering and bookshelf features.

#### Story 1
**User Story:**  
As someone who is interested in trying out new series, I want to know what other people think is the best so that I can read good stories.

* **Acceptance Criterion 1:** Given that I'm looking for a new series, when I search for most popular, then series which are both recently popular and all-time popular appear.
* **Acceptance Criterion 2:** Given that I've enjoyed a series, when I want to support the author, then I can like or support the series.


---

#### Story 2
**User Story:**  
As someone who is interested in uploading my work onto this site, I want people to easily find my work.

* **Acceptance Criterion 1:** Given that I have a new chapter to upload, when I go through the uploading process, then the process should be quick and intuitive.
* **Acceptance Criterion 2:** Given that I am posting a new work, when I upload it, then I can add tags to make my series more discoverable.

---

#### Story 3
**User Story:**  
As someone who is actively following a series, I want to know when a new chapter is out.

* **Acceptance Criterion 1:** Given that when a series I'm interested in uploads a new chapter, then I should get a notification about it.
* **Acceptance Criterion 2:** Given that I'm interested in other works by the same author, when they upload a new work, then I should recommend it.

---

#### Story 4
**User Story:**  
As someone who doesn't have a lot of time to read, I want to be able to quickly jump back in where I left off.

* **Acceptance Criterion 1:** Given that I'm entering the app, when I go into my series, then I can easily find the chapter I left off.
* **Acceptance Criterion 2:** Given that I'm reading multiple series at once, when I'm switching between them, then my reading progress for both should be saved.

---

#### Story 5
**User Story:**  
As someone who wants to find a specific series, I want to be able to search with very specific and niche filters to find my preferred media.

* **Acceptance Criterion 1:** Given that I'm looking for a specific series, when I search by "Comedy" and "Completed", then I should be able to find series that are of the comedy genre and are a completed series.
* **Acceptance Criterion 2:** Given that I'm searching for a new series, when I filter by a tag, then there should not be any mislabeled titles.

### Decisions
- **Concept Selection**: Adopted Idea A & Idea B (a list-style UI featuring advanced tag filtering, a personal home library/bookshelf, and a recent reads pop-up to resume progress)

- **Target Audience & Scope**: Focus initial design efforts on improving navigation for active Manga/Manhwa readers while streamlining the chapter upload workflow for creators

### Next Steps
- [ ] Implement general UI/layout and primary buttons (Iven, Now)

_Source: [repo version at this commit](https://github.com/heightcomplex/CSSD1161-TheArchivists/blob/b3633f4ea729e42ac9f0a690bbcc5d08dcf67509/docs/design/user-stories.md)_


## Architecture & Components

### Context
This section covers the architecture for this project, including software, platforms, and distribution methods.

### Content
- Prototyped completely in Figma
- Java for mobile app
- Distributed through this repository and mobile app stores

### Decisions
- Application will be developed as a mobile application - Sylvia, 10/20/26
- All development will occur within this GitHub repository - Iven, 10/13/26

### Next Steps
- [ ] Determine which platforms project will be released for (Prahalad, 10/30/26)
- [ ] Link Figma prototype to repository (Alyssa, 10/30/26)


_Source: [repo version at this commit](https://github.com/heightcomplex/CSSD1161-TheArchivists/blob/b3633f4ea729e42ac9f0a690bbcc5d08dcf67509/docs/design/Architecture.md)_

## Data & Content

### Context:
This segment will include what the website will hold in term of data and content that will be displayed for public view. That will include anything about user information and uploaded information on the website

### Content
- offline access
    - indie file availability
        - verification required for editing access
    - no login required for website access
- uploaded book information
    - images
    - text
        - hashtags
        - book marks
- reviews
    - rating system

### Decisions
- verify whether or not the list is adequate, too much or too little - alyssa, october 20th

### Next Steps
- [ ] verify with groupmates - alyssa, october 20th


_Source: [repo version at this commit](https://github.com/heightcomplex/CSSD1161-TheArchivists/blob/b3633f4ea729e42ac9f0a690bbcc5d08dcf67509/docs/design/Data-content.md)_


## Risks & Constraints

### Context

#### Clarify Risks & Constraints

### Content

#### 1. Risk/constraint 1: Inaccurate genre categorization/Lack of advanced filters

incorrectly categorized books under each genre section as well as lacking search filters

Genres provided are extremely broad and do not help narrow down genres

#### 2. Risk/constraint 2: Unable to browse through many different series at once due to inefficient use of space

Lack of adaptability to different screen sizes, especially on mobile

Large cover panels and unresponsive UI prevent smooth browsing

#### 3. Risk/constraint 3: Difficult to find chapters where the user left off

When opening a new book to read the most recent chapters show up first and it is difficult to get to the first books in the series

### Decisions (if any)

- TBD

### Next Steps

- [ ] TBD
- [ ] TBD


_Source: [repo version at this commit](https://github.com/heightcomplex/CSSD1161-TheArchivists/blob/b3633f4ea729e42ac9f0a690bbcc5d08dcf67509/docs/design/Risk-constraints.md)_
