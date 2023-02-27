## :hammer: Project dependencies
- **Linux / Mac / WSL**
- **Docker** - https://www.docker.com/
- **Node 18.x.x**

## :biking_woman: Database
Ask for database developpment backup file to a project Admin.
- **Lead Front & devops :** [Julien-Goletto](https://github.com/Julien-Goletto)
- **Lead Back:** [BenoitSafari](https://github.com/BenoitSafari)  

Extract **database_public.tar** and **database.tar** to project root, then execute the following scripts:
- `npm run install`
- `npm run dev-build`
- `npm run restore-db`

## :key: Environment variables

Create a `.env` file at the root of the project and `.env.local` in the **app folder**, then declare the following variables.  
*(Ask a project admin for sensitive informations).*

```
# ENV
POSTGRES_PASSWORD=
POSTGRES_USER=cinevoraces
POSTGRES_DB=cinevoraces
POSTGRES_URL=
POSTGRES_HOST=postgres
POSTGRES_PORT=5432
PGADMIN_DEFAULT_EMAIL=cinevoraces@gmail.com
PGADMIN_DEFAULT_PASSWORD=

CLOUDINARY_URL=
PASS_REGEXP='^(?=.*[A-Z])(?=.*[!#$%*+=?|\-])(?=.*\d)[!#$%*+=?|\-A-Za-z\d]{12,}$'
JWT_SECRET=secret
NODEMAILER_HOST=
NODEMAILER_MAIL=
NODEMAILER_PASSWORD=
COOKIE_SECRET=
API_PORT=3005
ROOT_PATH='/api'

NEXT_PUBLIC_TMDB_KEY=
NEXT_PUBLIC_API_BASE_URL_CSR=http://localhost:3005
NEXT_PUBLIC_API_BASE_URL_SSR=http://cinevoraces_api:3005
NEXT_PUBLIC_PASS_REGEXP='^(?=.*[A-Z])(?=.*[!#$%*+=?|\-])(?=.*\d)[!#$%*+=?|\-A-Za-z\d]{12,}$'
NEXT_PUBLIC_DISCORD_INVITE_URL=
```

```
# ENV LOCAL

# Next build specific env variables, that should not be hardcoded in next.config.js
# For some reason .env.local doesn't accept a classic regex pattern such as in ordinary .env
TMDB_KEY=
API_BASE_URL_CSR=http://localhost:3005
API_BASE_URL_SSR=http://cinevoraces_api:3005
DISCORD_INVITE_URL=
# Next bug does not consider sharp auxiliary until you specify a module path as env variable
NEXT_SHARP_PATH=/tmp/node_modules/sharp

```

## Notes
- The default password for test users is `Cinevoraces2022!`
- Use `npm run dump-db` to backup your container datas (DB + Public files)
- Use `npm run restore-db` to restore a backup archive you previously copied inside data/backups. A prompt will ask you the name of the archive, just omit the .tar extension.