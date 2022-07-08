Welcome to the release notes for this App. Below you will find an overview of all the 
changes we did for each release. We try to be as detailed as possible and include all 
bugs we have fixed, features we have added and things that may have changed. If you have
questions about a particular release, don't hesitate to contact our support team!

# v0.1.1

* Improve handling resolving data validation that have dependencies
* Improve error message reporting to user
* Handle `ValidationRule` check function to return dict (in addition to object) type
* Minor UI fixes
* Expose the `ValidationWidget` class through the app (or other EAF to access)
* Rename hook `data_validator.py` => `data_validation.py`.
* Rename app title `Scene Data Validation` => `Data Validation`

# v0.1.0

* Initial release of the Data Validation App
* The App provides the user interface to perform data validation in a DCC (rules to validate are passed to the App)
* The App provides an API to perform data validation in a headless state (no user interface)
