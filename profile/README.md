# Bond Studio AI Repositories

## Action

- [`action-authenticate`](https://github.com/bond-studio-ai/action-authenticate): Initializes authenticated actions and provides access to app token and PULUMI_ACCESS_TOKEN env variable.
- [`action-decrypt-file`](https://github.com/bond-studio-ai/action-decrypt-file): Decrypts a file using OpenPGP

## Documentation

- [Developer Onboarding and Local Development](https://bondstudio.getoutline.com/doc/developer-onboarding-and-local-development-3OAH3BrJDx) in Outline covers local setup and points members to the repository guide.
- [Infrastructure and service access](https://bondstudio.getoutline.com/doc/set-up-n1VcuyhFTO) in Outline covers cloud resources, credentials and hosted databases.
- [`service-logging-standard`](https://github.com/bond-studio-ai/.github/blob/main/docs/observability/service-logging-standard.md): Logging contract for active Bond services, jobs, workflows, mobile apps, and runtime workloads.

## Experimental

- [`experimental-catalog-ingestion`](https://github.com/bond-studio-ai/experimental-catalog-ingestion): Catalog ingestion experimental implementation.
- [`scripts/variants`](https://github.com/bond-studio-ai/scripts/tree/main/variants): 3D model variant creation scripts.

## Infrastructure

- Google Cloud infrastructure is managed with Pulumi. The member guide lists the application infrastructure, organization landing zone and database repositories.
- [`infrastructure-pulumi-aws`](https://github.com/bond-studio-ai/infrastructure-pulumi-aws): Infrastructure as code for AWS resources using Pulumi.
- [`infrastructure-pulumi-aws-lowes`](https://github.com/bond-studio-ai/infrastructure-pulumi-aws-lowes): Infrastructure as code for AWS resources using Pulumi.

## Ios

- [`ios-studio-prototype`](https://github.com/bond-studio-ai/ios-studio-prototype): Prototype iOS application for room design studio.
- [`ios-certificates`](https://github.com/bond-studio-ai/ios-certificates): Match appstore certificates storage
- [`ios-capture-sans-lidar`](https://github.com/bond-studio-ai/ios-capture-sans-lidar): Capture app for iOS that does not use LiDAR sensor.

## Lambda

- [`lambda-image-processing`](https://github.com/bond-studio-ai/lambda-image-processing): Lambda function for processing images.
- [`lambda-gltf-compressor`](https://github.com/bond-studio-ai/lambda-gltf-compressor): Lambda function for compressing GLTF files.

## Mobile

- [`mobile-design-studio`](https://github.com/bond-studio-ai/mobile-design-studio): Mobile application for the room design studio.

## Package

- [`package-nodejs-bond-cli`](https://github.com/bond-studio-ai/package-nodejs-bond-cli): NodeJS CLI Tools for Bond Studio AI
- [`package-nodejs-design-generation-checker`](https://github.com/bond-studio-ai/package-nodejs-design-generation-checker): Node.js package for checking design compatibility among all their products.
- [`package-nodejs-materials-list-generator`](https://github.com/bond-studio-ai/package-nodejs-materials-list-generator): Node.js package for generating materials list from room designs.
- [`package-nodejs-bond-ts-core`](https://github.com/bond-studio-ai/package-nodejs-bond-ts-core): Core TypeScript library for bond studio projects.
- [`package-nodejs-access-control-middleware`](https://github.com/bond-studio-ai/package-nodejs-access-control-middleware): Node.js middleware for access control in web applications.
- [`package-nodejs-pulumi-components`](https://github.com/bond-studio-ai/package-nodejs-pulumi-components): Reusable Pulumi components for Node.js infrastructure projects.
- [`package-nodejs-shared-utils`](https://github.com/bond-studio-ai/package-nodejs-shared-utils): Node.js package containing shared utility functions.
- [`package-nodejs-api-contract`](https://github.com/bond-studio-ai/package-nodejs-api-contract): Node.js package for API contract definitions.
- [`package-nodejs-widget-sdk`](https://github.com/bond-studio-ai/package-nodejs-widget-sdk): Node.JS widget SDK for integrating web application via iframe.

## Scheduled

- The scheduled workflows run nightly Cloud SQL backups.

## Service

- [`service-catalog`](https://github.com/bond-studio-ai/service-catalog): Service for managing product catalog data.
- The Layout service owns room layouts, scans and measurements.
- [`service-api-gateway`](https://github.com/bond-studio-ai/service-api-gateway): API Gateway for routing requests to various services.
- [`service-users`](https://github.com/bond-studio-ai/service-users): The users service manages info about people & organizations who use our software
- [`service-access-control`](https://github.com/bond-studio-ai/service-access-control): Service for storing user premission data
- [`service-product-search`](https://github.com/bond-studio-ai/service-product-search): Search service for products in our catalog.
- [`service-room-design`](https://github.com/bond-studio-ai/service-room-design): A backend service for managing room designs.

## Shared

- [`shared-workflows`](https://github.com/bond-studio-ai/shared-workflows): Templates for shared CI configurations across different projects.

## Web

- [`web-admin`](https://github.com/bond-studio-ai/web-admin): Unified admin web application for Bond internal tools.
- [`web-internal`](https://github.com/bond-studio-ai/web-internal): Internal web application for managing catalog and rooms.
- [`web-app`](https://github.com/bond-studio-ai/web-app): Web application for the room design studio.
- [`web-modeling-3d-viewer`](https://github.com/bond-studio-ai/web-modeling-3d-viewer): 3D viewer to visualize models within the room design studio in web.
- [`web-panorama-viewer`](https://github.com/bond-studio-ai/web-panorama-viewer): Web application for viewing panoramic images.
- [`web-configurator`](https://github.com/bond-studio-ai/web-configurator): Web application for configuring room designs.
- [`web-ai-search-evaluation`](https://github.com/bond-studio-ai/web-ai-search-evaluation): Web application for evaluating AI search results across multiple versions.

## Workflow

- [`workflow-scan-post-processing`](https://github.com/bond-studio-ai/workflow-scan-post-processing): Workflow for post-processing scan data.
- [`workflow-project-creation`](https://github.com/bond-studio-ai/workflow-project-creation): Workflow for creating new projects.
- [`workflow-scrape-windmill`](https://github.com/bond-studio-ai/workflow-scrape-windmill): Workflow for scraping data from Windmill.
- [`workflow-service-build-scraper`](https://github.com/bond-studio-ai/workflow-service-build-scraper): Workflow for scraping data from Build.com products as a standalone service.
- [`workflow-design-generation-scripts`](https://github.com/bond-studio-ai/workflow-design-generation-scripts): Scripts for generating designs in the design generation workflow.
- [`workflow-design-generation`](https://github.com/bond-studio-ai/workflow-design-generation): Workflow for generating designs based on user input and catalog data.
- [`workflow-service-beta-environment-manager`](https://github.com/bond-studio-ai/workflow-service-beta-environment-manager): Workflow for managing beta environments for services.
- [`workflow-scrape-ingestion`](https://github.com/bond-studio-ai/workflow-scrape-ingestion): Workflow for scraping and ingesting data from various sources.
