# job-tracker-app-web-angular

Angular SPA frontend for the Job Tracker application. Phase 2 implementation consuming the same API gateway as the React frontend, demonstrating a frontend-agnostic backend design.

## Technology
- Angular 17+
- TypeScript
- Auth0 Angular SDK
- Angular Router
- HttpClient

## Getting started

```bash
npm install
ng serve
```

## Environment variables

Update `src/environments/environment.ts`:

```typescript
export const environment = {
  production: false,
  apiBaseUrl: 'http://localhost:5000',
  auth0Domain: 'your-tenant.auth0.com',
  auth0ClientId: 'your-client-id',
  auth0Audience: 'your-api-audience'
};
```

## Project structure

```
src/
  app/
    core/           # Auth guards, interceptors, singleton services
    shared/         # Shared components, pipes, directives
    features/
      jobs/         # Job requisition module
      contacts/     # Contact management module
      journal/      # Activity journal module
      resumes/      # Resume management module
      settings/     # Notification settings module
  environments/
```

## Note
This frontend is a Phase 2 deliverable. The React frontend (job-tracker-app-web-react) is the primary MVP implementation.
