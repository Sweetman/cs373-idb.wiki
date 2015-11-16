# Scrum
### What is Scrum?

You've probably heard of this word being thrown around along with the word **agile development**. These seem to be the latest buzzwords amongst companies.

Scrum is a framework and an agile methodology that can be applied and utilized during any project, however, it's most often used during software development. Scrum is based off a series of iterations calls "sprints", interval-ed development phases where the length of each phase is primarily dependent on the scale of the project, the difficulty, or the number of tasks at hand. These iterations provide a framework for consistently shipping/pushing code on regular basis while providing a tangible sense of progress and success with each sprint. After every iteration, the team has a better understanding of its current velocity (development rate) as well as the key skill of being able to estimate the time-to-completion of specific tasks.

# PlanIT Poker
[PlanIT Poker](http://www.planitpoker.com/board/#/rooms) is a light-weight planning, poker app that allows Agile project teams estimate projects easily. This web application provides a number of different development methodologies including Fibonacci, Sequential, Scrum, etc. For our development purposes, we've decided to implement or create a "Room" where we've utilized the Scrum methodology for the purpose of familiarizing ourselves with this framework of development and better understanding real-time, industry practices.

Below is a subset of the stories we've written/created during the course of our development cycle including the average scrum/vote rating:

**1. Implement search capability**
   * Estimate Time: 5 hours
   * Assumptions: We had a basic understanding of potential ways of implementing the search functionality as provided by this link [here](http://antjanus.com/blog/tutorials/using-postgresql-as-a-search-engine/). We're assuming that the search functionality is as simple as adding a SQL query with a "LIKE" clause.
   * Actual Time: 8 hours
   * Average Votes: 5

**2. Refine the data models**
   * Estimate: 2 hours
   * Assumptions: Most of our data models are already created, now we're modifying it to account for data model changes and removing excess attributes that are un-needed.
   * Actual: < 2 hours
   * Average Votes: 2

**3. Create new data-crawlers/web-scrapers for recent games and summoner stats**
   * Estimate: 4 hours
   * Assumptions: Based off of data model design changes and discussion, we'll have to create new scrapers for new entities. We're assuming that we can just base these designs off of our previous data-crawlers/scrapers.
   * Actual: 2 hours
   * Average Votes: 4

**4. Create association table to keep track of summoner, champion pairs in a game**
   * Estimate: 2 hours
   * Assumptions: Logically speaking, this shouldn't be too hard, but we're having issues with how to implement it. 
   * Actual: 2 hours
   * Average Votes: 2

**5. Create a 10 minute presentation**
   * Estimate: 3 hours
   * Assumptions: How hard can a 10 minute presentation be?
   * Actual: 3 hours
   * Average Votes: 3

**6. Implement the other group's API on a separate page within the web-application**
   * Estimate: 3 hours
   * Assumptions: It seems like the other group's Nobel Peace Prize API was pretty well documented and created, so we figured we won't have to spend much time learning how to use it. Clint has a really good idea of how to implement it using a Map/graph sorta tool.
   * Actual: 5 hours
   * Average Votes: 3

**7. Implement a map to pin-point data obtained from the Nobel Peace Prize API**
   * Estimate: 3 hours
   * Assumptions: Integrating this with the current web application is turning out to be more difficult than imagined. 
   * Actual: 5 hours
   * Average Votes: 3

**8. Create a critique of our website including: what we did well, what we learned, what we could do better, and what puzzles us**
   * Estimate: 1 hour
   * Assumptions: Shouldn't be too difficult to do.
   * Actual: <1 hour
   * Average Votes: 1

**9. Create a critique of another group's website including: what they did well, what we learned from their website, what they could do better, and what puzzles us about their website**
   * Estimate: 1 hour
   * Assumptions: Shouldn't be too difficult to do.
   * Actual: <1 hour
   * Average Votes: 1

**10. Revamp the front-end to reflect the design changes we're making to the data models**
   * Estimate: 5 hours
   * Assumptions: Doing anything with front-end takes a long time. This will probably take longer than what we've estimated it to be.
   * Actual: 10 hours
   * Average Votes: 5