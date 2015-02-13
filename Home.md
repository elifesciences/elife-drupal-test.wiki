### Step 1. Setup site locally

Clone the repository and install the site locally using the elife_kickstart profile. If you're confident using drush you can use the following drush command:

```bash
drush si elife_kickstart --sites-subdir=default --db-url=mysql://root:root@127.0.0.1/elife_drupal_test_db --account-name=admin --account-pass=admin --site-mail=admin@example.com --site-name="eLife Drupal Profile" --yes
```

You will of course need to change the database connection string to match the credentials for the local database you have setup for this test site.

### Step 2. Familiarise yourself with the setup

A distribution has been setup enabling a number of modules and setting some configuration. Ask questions.

### Step 3. Set up a fork of the git repo.

Fork the project on github to your personal account. Setup your forked repo as an additional remote server locally.

### Step 4. Download a favourite module or theme

Download a favourite module or theme. Rather than simply enabling it in the UI, ensure the module/theme will be enabled if the site is re-installed.

Create a feature branch in git for this work and publish it to your repo. Submit a pull request to a specific branch on the elifesciences repository.

### Step 5. Create an editor role - Behat

Create a new feature branch from the master branch with the purpose of creating an editor role. The editor role behaviour has been described in a couple of behat tests.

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

See: https://travis-ci.org/elifesciences/elife-drupal-test/builds/50620520

Prepare a pull request to a specific branch on the elifesciences repository meeting these acceptance criteria.

### Step 6. Create resources API feature - Behat

Create a new feature branch from the master branch with the purpose of implementing the resources API feature.

eLife has a publicly accessible resources API: http://api.elifesciences.org/v2

The documentation is available here: http://api.elifesciences.org/docs/#!/v2

An example of a query is: http://api.elifesciences.org/v2/articles/10.7554/eLife.00471/pdf?format=json

Create a module that meets the acceptance criteria:

```yaml
# sites/all/tests/behat/features/resources.feature
@resources
Feature: Resources
  So that I can read an article while I am away from my computer
  As an website user
  I want to be able to able to print out resource material

  Scenario Outline: I should see a link to the Article PDF on the article page
    Given I am on "<url>"
    Then I should see the link "Article PDF"

    Examples:
      | url |
      | content/10.7554/eLife.00471 |
      | content/10.7554/eLife.03058 |

```

See: https://travis-ci.org/elifesciences/elife-drupal-test/builds/50620520

Prepare a pull request to a specific branch on the elifesciences repository meeting these acceptance criteria.