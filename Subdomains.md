Subdomains are currently not working as you would expect.

We invested hard into retaining state throughout the app with cookies; this was done because we actually have separate Angular apps. Sure, the client itself is a SPA, but we have multiple SPAs (i.e. VIP, checkin, auth). We are using cookies with the follow format to pass between these SPAs.

### All use and have access to:

    {
        path: '/',
        domain: '.localhost'
    }

### /app uses:

    {
        path: '/',
        domain: 'subdomain.domain.com'
    }

### /vip uses:

    {
        path: '/',
        domain: 'domain.com'
    }
