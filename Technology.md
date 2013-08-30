## Infrastructure
- **Server**: [Chef](https://github.com/opscode/chef) with [Vagrant](http://www.vagrantup.com/)
    - **CDN**: [CloudFlare](https://www.cloudflare.com/)
        - Only the Core runs on a web-server, rest are just static to end users
    - [uWSGI](http://uwsgi-docs.readthedocs.org/en/latest/) on [Nginx](http://wiki.nginx.org/Main)
    - Deployment
    - Local development
        - Development test data
- **Language**: [Python 2.7](http://docs.python.org/2.7/)
- **Web framework**: [Flask](http://flask.pocoo.org/)
- **User & Content Database**: [PostgreSQL](http://www.postgresql.org/docs/9.1/interactive/index.html)
- **Memory, ORM caching**: [Redis](http://redis.io/documentation)
- **Search**: Redis autocomplete, then [ElasticSearch](https://github.com/elasticsearch/elasticsearch)
- **Primary ORM**: [SQLAlchemy](http://www.sqlalchemy.org/) with [Flask-SQLAlchemy](http://pythonhosted.org/Flask-SQLAlchemy/)
- **Documentation**: Github Wiki
    - **API Doc**: [Sphinx](http://sphinx-doc.org/) from inline docstrings using the [NumPy](https://github.com/numpy/numpy/blob/master/doc/HOWTO_DOCUMENT.rst.txt) convention
    - **Versioning**: [SemVer](http://semver.org/)
- **Version control**: [GitHub](http://github.com/)
- **Machine learning**: [NumPy](http://www.numpy.org/) + [SciPy](http://www.scipy.org/) + [Scikit-Learn](http://scikit-learn.org/stable/)
- **Continuous integration**: [TravisCI](https://travis-ci.org/)
- **Blogging**: [Wordpress.com](http://wordpress.com)
- **Feedback**: Github Issues, [StackOverflow](http://stackoverflow.com), [UserVoice](http://uservoice.com)
- **Media page**: [Totemapp](http://totemapp.com)
- **Social**: [Twitter](http://twitter.com/descovrirorg), [Facebook](https://www.facebook.com/descovrir), [Google+](https://plus.google.com/102422704401628739470/posts), Github, [Wordpress](http://descovrirorg.wordpress.com/)
- **Analytics**: [Google Analytics](http://google.com/analytics) & in-house
- **Email accounts**: [Google Apps](http://apps.google.com)
- **Cloud storage**: [Google Drive](http://drive.google.com), [Dropbox](http://dropbox.com)
- **Authentication & Authorization**: Traditional Login + [OAuth2.0](http://oauth.net/2/)
- **Events, messaging, queues**: [Celery](http://www.celeryproject.org/), [RabbitMQ](http://www.rabbitmq.com/), Redis
- **Database admin** - [Flask admin](https://github.com/mrjoes/flask-admin/)
- **Package management** - [pip](https://pypi.python.org/pypi/pip), [npm](https://npmjs.org/), [bower](http://bower.io/)
- **Interface Formatting**
    - Try to match the [Google JSON Styleguide](http://google-styleguide.googlecode.com/svn/trunk/jsoncstyleguide.xml)
    - IE < 10 has issues with subdomains & methods other than GET and POST
    - Put verbs in params: `_method`
    - See [ember.js](http://emberjs.com/guides/models/the-rest-adapter/) models too
- **Test suites**
    - Python: 
        - BDD: [Behave](http://pythonhosted.org/behave/)
        - Unit: [unittest](http://docs.python.org/2/library/unittest.html)
        - Lint: [pep8](http://www.python.org/dev/peps/pep-0008/) via [pep8.py](http://pep8.readthedocs.org/en/latest/intro.html)
        - Coverage: [Coverage.py](http://nedbatchelder.com/code/coverage/)
    - Script: 
        - BDD: [Cucumber.js](https://github.com/cucumber/cucumber-js)
        - Unit: [CasperJS](http://casperjs.org/)/[Jasmine](http://pivotal.github.io/jasmine/)/[Mocha](http://visionmedia.github.io/mocha/)/[QUnit](http://qunitjs.com/) where needed
        - Lint: [JSHint](http://www.jshint.com/)
        - Coverage: [Istanbul](https://github.com/gotwarlost/istanbul)
    - Style:
        - Diff: [PhantomCSS](https://github.com/Huddle/PhantomCSS)
- **Transactional email** - [Mandrill](http://mandrill.com/) or [Amazon SES](http://aws.amazon.com/ses/)
- **UIs**
    - Style compiler - [Stylus](http://learnboost.github.io/stylus/)
    - Style framework, boilerplate - Custom, based on [TWBootstrap](http://getbootstrap.com/), [HTML5 B](http://html5boilerplate.com/), and [Foundation](http://foundation.zurb.com/)
    - Script frameworks - [Coffeescript](http://coffeescript.org/), [jQuery](http://jquery.com/), [Ember.js](http://emberjs.com/) or [Backbone.js](http://backbonejs.org/), [Require.js](http://requirejs.org/), [Modernizr](http://modernizr.com/)
    - Script utilities - [Select2](http://ivaynberg.github.io/select2/), [Moment](http://momentjs.com/), [Uglify](https://github.com/mishoo/UglifyJS), [Intro.js](http://usablica.github.io/intro.js/)
    - Script data visualization - [D3.js](http://d3js.org/)
    - Script boilerplate - Custom built
    - Script documentation - [Docco](http://jashkenas.github.io/docco/)
    - Script templates - [Handlebars](http://handlebarsjs.com/)
    - User content template system - [Markdown](http://daringfireball.net/projects/markdown/) with extensions for [Tex](http://www.tug.org/), Footnotes, Tables, Code, Graphviz Dot, Media Embeds, Definition Lists, Super/subscript -- See [Pandoc](http://johnmacfarlane.net/pandoc/) & [MathJax](http://www.mathjax.org/)
    - Compilation - [Grunt](http://gruntjs.com/) & [Bower](http://sindresorhus.com/bower-components/)
    - Search engine access - [Node seo server](https://npmjs.org/package/seoserver)
- **Monitoring** - [Pingdom](https://www.pingdom.com/), [New Relic](http://newrelic.com/) (Free)
- _hold_ User research tools
    - Split test
    - Accessibility
    - [Card sort](http://conceptcodify.com)
    - Prototype testing
    - [Heatmap](http://www.crazyegg.com/)
    - Mobile testing
    - Remote usability
    - [Surveying](http://surveymonkey.com)
    - Web Analytics - Google Analytics
    - Wireframes & diagrams
- _hold_ Analytics Databases (Mongo? PostgreSQL? Hadoop? Neo4J? Riak?)

## Sections

- Core (API)
    - API core build first, separate from UIs
    - Database, Analysis
- Contribute UI
    - Interface for uploading content, practice, and designing application
    - Developing content relationships
    - Content feedback and peer review
- Learn UI
    - Primary learner interface
    - Learner data and progress
    - Most adaptive UI, language, technology, location...
- Analyze UI
    - Open anonymous statistics
    - Large-to-small picture
    - Useful for data scientists and educational scientists
    - Allows some querying
- Moderate UI
    - Additional interface for moderating discussion, content, conflicts
    - Promote conflict resolution strategies
    - Use democracy
- Mentor UI
    - Interface for learning by teaching
    - Answer learner questions on given topic
    - Suggest content changes by learner issues

## Routing

**ui/index.html**
- /, /login, /settings, /logout, /terms, /contact ...
- /learn, /learn/*
- /contribute, /contribute/*
- /analyze, /analyze/*
- /moderate, /moderate/*
- /mentor, /mentor/*

**api/index.py**
- /api/*

**External applications**
- /blog, /support, /questions, /feedback, /docs, /api/docs ...