### Requirements

- Drush 10.x (provided in repo, no global requirement)
- Local AMP stack setup (e.g. LAMP, MAMP, XAMPP etc)
- Composer
- Node.js (min version 12.x)
- Terminus

### Installation

- Create your local project root folder, and run:
- Note for local setup, point the webserver to `root/web`

## Basic Syd

```
terminus site:create --org 6fd67fed-73b4-4aec-b1b2-b4b96ef29e22 --region EU -- <site_name> <site_label> 6ef20ca7-d770-460b-a3eb-c58b6b2fe98a
```

## Syd Spektrix
```
terminus site:create --org 6fd67fed-73b4-4aec-b1b2-b4b96ef29e22 --region EU -- <site_name> <site_label> ** TBC **
```


- From the Pantheon dashboard open the dev url (`Visit Development Site`)
- Install Drupal as normal, saving login info to a new TClients Site
- On your local machine run:
```
terminus drush <site_name>.dev -- config-set "system.site" uuid "c5930f40-0328-4218-bf9e-6ab7c21a210b" -y
terminus drush <site_name>.dev -- cim -y
```
e.g.
```
terminus drush untitled.dev -- config-set "system.site" uuid "c5930f40-0328-4218-bf9e-6ab7c21a210b" -y
terminus drush untitled.dev -- cim -y
```
- On the site, rebuild user permissions when prompted
- Once complete, change the site to run on `Git` mode from the Pantheon dashboard
- Get the repo url and clone to your local machine
- Run `composer install` from the root directory
- Create `<root>/web/sites/default/settings.local.php` & update `<root>/web/sites/development.services.yml` adding the code from [here](https://github.com/TincanPipPip/Syd-Upstream/wiki/D8-Local-development)
- Get the Hash Salt from Pantheon and add to `settings.local.php` e.g.
```
terminus drush <site_name>.dev -- ev 'return getenv("DRUPAL_HASH_SALT")'
```
- Download the DB from Pantheon, import locally

## Theming
- Run `npm i` from the site root directory
- Run from your root directory:
```
git update-index --assume-unchanged webpack.mix.js 
```
- Set your local domain in `webpack.mix.js` L:19
- Run `npm start` to begin local development
- Run `npm run-script production` before adding/commiting/pushing to the repo