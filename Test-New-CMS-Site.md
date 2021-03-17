> **Draft**: These instructions are a bare-bones unpolished set of steps that point to some available resources.

# Via Local CMS Docker Image

1. Have an existing [Core-CMS](https://github.com/TACC/Core-CMS/blob/main/README.md).
2. Set up your CMS for [Custom Resources per CMS Project](https://github.com/TACC/Core-CMS/blob/main/README.md#optional-custom-resources-per-cms-project) for the appropriate project.

# Via Remote CMS Docker Image

1. Have an existing [Core-CMS](https://github.com/TACC/Core-CMS/blob/main/README.md) (or [Core-Portal](https://github.com/TACC/Core-Portal/blob/main/README.md)).
2. Set up your CMS for [Custom Resources per CMS Project](https://github.com/TACC/Core-CMS/blob/main/README.md#optional-custom-resources-per-cms-project) for the appropriate project.
3. Update the relevant `docker-compose` config file `services`:`cms`:`image` value to point to a provided image tag.