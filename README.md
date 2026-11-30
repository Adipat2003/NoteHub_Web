# NoteHub

A student notes sharing prototype by Lohit Muralidharan and Aditya Patel. The repository contains a React and TypeScript client, a Django REST API backed by SQLite, and a separate Express comments prototype. The client also uses Firebase services.

## Status

This is an unfinished historical prototype. The Express comment routes return HTTP 501 because their handlers are unimplemented. The Django API stores user passwords as plain text and exposes user records, so it is unsuitable for real accounts or public deployment. The previously committed database has been removed from the current version, but remains in Git history. Use only disposable local data.

## Local development

- The client is in `client/`. Its existing lockfile describes its Node dependencies. Configure the `REACT_APP_*` Firebase values referenced in `client/src/web/Firebase/Firebase.ts`, then run `npm ci` and `npm start` in that directory.
- The Django API is in `server/` and is called by the client at `http://127.0.0.1:8000`. It imports Django and Django REST Framework, but this repository does not record their versions or provide a Python dependency lockfile. With compatible dependencies installed, run `python manage.py migrate` and `python manage.py runserver` in that directory. Use a fresh local SQLite database rather than real account data.
- The Express prototype is in `server2/`. Run `npm ci` and `node server.js` in that directory to start it on port 4000. Its comment operations are placeholders.

Firebase configuration and access to an appropriately configured Firebase project are required for client features that use Firestore or Storage. Full application behavior depends on that external service and was not verified by the local server startup check.
