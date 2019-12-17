## Common

Project demo should contain:

- scheme of flow/pipelines
- repository of your code (pipeline)
- working pipeline
- demo shouldn't be not longer than 10 mins

Application requirements:

- Versioning
- DB inside
- User data

> As example can be any from this list of [CMS](https://en.wikipedia.org/wiki/List_of_content_management_systems)

## CI

Organize CI:

- Git repository for application
  - branches, README.md
- Git repository for pipeline code
  - branches, README.md
- Push/merge/commit reaction
  - Code validation
  - Container deployment/image build
  - Any kind of tests

## CD

Develop and delivery CD solution for your application:

Pipelines:

- Green deployment
- Upgrade (keep user data)
- Rollback if deployment failed
- Notification
- Performance testing for your Pipeline