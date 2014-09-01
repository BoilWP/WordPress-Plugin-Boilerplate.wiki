# Grunt - Integration#

A set of grunt tasks to integrate i18n tools and Transifex to your WordPress Plugin Boilerplate Grunt workflow.

* Creates pot.

* Creates pot and pushes it to Transifex.

* Pulls translations from Transifex and creates the .mo files.

* Extras: Builds a zip folder of all your files - Ready to use.

## Requirements

* Node.js - [Install Node.js](https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager)
* Grunt-cli and Grunt (`npm install grunt-cli -g`)
* Transifex Client - [Install tx client](http://docs.transifex.com/developer/client/setup)

## Getting started

If you haven't used [Grunt](http://gruntjs.com/) before check out Chris Coyier's post on [getting started with Grunt](http://24ways.org/2013/grunt-is-not-weird-and-hard/).

And for more WP-Grunt tools check out Devin Price's post [Using Grunt with WordPress Themes](http://wptheming.com/2014/05/grunt-wordpress-themes/).

Clone this repo, cd to the directory, run `npm install` to install the necessary packages.

```
git clone https://github.com/seb86/WordPress-Plugin-Boilerplate
cd wordpress-plugin-boilerplate
npm install
grunt
```

##Configuration

### TX client config file

In .tx->config replace the project_slug and the pot_slug by your own Transifex project data.

### Creates pot

In your Gruntfile.js, replace in the section named `makepot` the data below:

```js
makepot: {
      options: {
        domainPath: '<%= plugin_dir.main %>/languages/',    // Where to save the POT file.
        exclude: ['build/.*'],
        mainFile: '<%= plugin_dir.main %>/wordpress-plugin-boilerplate.php',    // Main project file.
        potComments: 'WordPress Plugin Boilerplate Copyright (c) {{year}}',      // The copyright at the beginning of the POT file.
        potFilename: 'wordpress-plugin-boilerplate.pot',    // Name of the POT file.
        updateTimestamp: true,    // Whether the POT-Creation-Date should be updated without other changes.
        processPot: function( pot, options ) {
          pot.headers['report-msgid-bugs-to'] = 'https://github.com/seb86/WordPress-Plugin-Boilerplate/issues\n';
          pot.headers['last-translator'] = 'WordPress Plugin Boilerplate <mailme@sebastiendumont.com>\n';
          pot.headers['language-team'] = 'WP-Translations <wpt@wp-translations.org>\n';
        }
      }
    },

```
### Creates pot and pushes it to Transifex

In your Gruntfile.js, replace in the section named `exec`  the -- minimum percentage value if needed:

```js
exec: {
      txpull: { // Pull Transifex translation - grunt exec:txpull
        cmd: 'tx pull -a --minimum-perc=100' // Change the percentage with --minimum-perc=yourvalue
      },
    },
```

That's it you're ready to `Grunt it` now with those commands!

## How it works

### Creates pot

`grunt makepot`

### Creates pot and pushes it to Transifex

`grunt makandpush`

### Pulls translations from Transifex and creates the .mo files

`grunt tx`

### Extras: Builds a zip folder of all your files - Ready to use

`grunt build`

### More infos - Thanks to ###

[grunt-wp-i18n](https://github.com/blazersix/grunt-wp-i18n) by Bradley Vercher to generate the .pot files.

[grunt-potomo](https://github.com/axisnodejs/grunt-potomo) by Axisnodejs to generate automatically the .mo files

[transifex client](https://github.com/transifex/transifex-client) the client command tool and much more...

All the [Grunt Crew](https://github.com/gruntjs/) & [@grappler](https://github.com/grappler) the i18n Petit-Suisse expert ;)