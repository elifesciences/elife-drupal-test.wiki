## Step 1. Setup site locally

Clone the repository and install the site locally using the elife_kickstart profile. If you're confident using drush you can use the following drush command:

```bash
drush si elife_kickstart --sites-subdir=default --db-url=mysql://root:root@127.0.0.1/elife_drupal_test_db --account-name=admin --account-pass=admin --site-mail=admin@example.com --site-name="eLife Drupal Profile" --yes
```

You will of course need to change the database connection string to match the credentials for the local database you have setup for this test site.

## Step 2. Familiarise yourself with the setup

A distribution has been setup enabling a number of modules and setting some configuration. Ask questions.

## Step 3. Set up a fork of the git repo.

Fork the project on github to your personal account. Setup your forked repo as an additional remote server locally.

## Step 4. Download a favourite module or theme

Download a favourite module or theme. Rather than simply enabling it in the UI, ensure the module/theme will be enabled if the site is re-installed.

Create a feature branch in git for this work and publish it to your repo. Submit a pull request to a specific branch on the elifesciences repository.

## Step 5. Create an editor role - Behat

Create a new feature branch from the master branch with the purpose of creating an editor role. The editor role behaviour has been describe in a couple of behat tests.

```yaml
# sites/all/tests/behat/features/home.feature
  @api
  Scenario Outline: View the homepage while logged in
    Given I am logged in as a user with the "<role>" role
    When I am on the homepage
    Then the response status code should be 200
    Then I should see "eLife Drupal Profile"
    And I should see "Log out"

    Examples:
      | role |
      | administrator |
      | editor |


# sites/all/tests/behat/features/editor.feature
@editor
Feature: Editor role
  In order to inform users of the latest news about the conference
  As an editor
  I want to be able to administer content

  @api
  Scenario: Access edit link while on content pages
    Given I am logged in as a user with the "editor" role
    When I am viewing a "page" node with the title "New Page"
    Then I should see the heading "New Page"
    And I should see the link "Edit"

```

Prepare a pull request to a specific branch on the elifesciences repository meeting these acceptance criteria.

