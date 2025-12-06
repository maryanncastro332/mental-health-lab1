As a student, I want a dashboard that tracks my study hours and breaks, so that I can balance productivity with wellness.

As a working professional, I want micro-break reminders during work hours, so that I can prevent burnout and stay energized.

As a parent, I want a family meal planner with nutrition filters, so that I can quickly create balanced menus for my household.

As a community member, I want to discover local wellness events nearby, so that I can connect with others and stay active.

As a general user, I want a sleep hygiene tracker with weekly insights, so that I can improve my rest and overall health.

 1: Feature: Stress Management Plan
  Scenario: Generate plan after completing assessment
    Given I am logged in as a student
    And I have navigated to the Stress Assessment page
    When I complete the 10-question assessment and submit it
    Then I should see a personalized 4-week stress management plan
    And the plan should include daily mindfulness prompts, weekly check-ins, and resource links

 2: Feature: Break Reminders
  Scenario: Set and receive reminders
    Given I am on the Break Reminders settings page
    When I set reminders for every 60 minutes between 9:00 and 17:00
    Then I should receive notifications at the scheduled times
    And each notification should include a 2-minute stretch or breathing tip

3:Feature: Family Meal Planner
  Scenario: Build a weekly menu
    Given I am on the Meal Planner page
    And recipes are tagged by nutrition (e.g., vegetarian, low sugar)
    When I filter recipes for "vegetarian" and add 7 dinners
    Then the planner should display a complete weekly menu
    And generate a consolidated shopping list grouped by category

4:Feature: Local Wellness Events
  Scenario: Discover and RSVP to an event
    Given location permissions are enabled
    And I am on the Events page
    When I search for "yoga" within 10 km
    Then I should see a list of relevant events with time and venue
    And I should be able to RSVP with one click

5:Feature: Sleep Hygiene Tracker
  Scenario: Log sleep habits and view insights
    Given I have created a sleep profile with my typical bedtime and wake time
    When I log my sleep and pre-bed habits for 7 consecutive days
    Then I should see a weekly report with sleep duration and consistency score
    And the report should provide 3 personalized recommendations



     
