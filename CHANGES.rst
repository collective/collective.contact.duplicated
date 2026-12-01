Changelog
=========


1.0.0 (unreleased)
------------------

- Plone 6.2 and Python 3 compatibility, dropped Plone 4. Added an uninstall profile.
  [laulaz, chris-adam]
- Added plone.meta configuration (tox, pre-commit, GitHub Actions).
  [chris-adam]
- Switched to PEP 420 native namespace packages.
  [chris-adam]
- Dropped support for Plone versions below 6.2.
  [chris-adam]
- Dropped Python 3.10: Plone 6.2 dev constraints (Zope 6.3) require Python 3.11.
  [chris-adam]
- Waited for the redirect after a merge in the robot tests (flaky on CI).
  [chris-adam]


0.6 (2022-08-19)
----------------

- Made buildout and tests running.
  [sgeulette]
- Protect compare view against xss
  [sgeulette]
- Avoided error in RelationList field when duplicated and canonical are set on the same field. We do not set a second
  RelationValue pointing to canonical. (ValueError: term values must be unique !)

0.5 (2018-01-04)
----------------

- Optimized back references update.
  [thomasdesvenain]

- Hide 'merge persons' option when we merge object with non-object.
  [thomasdesvenain]

- Revert: do merge action with Manager role.
  It allowed to make actions without accurate permissions.
  [tdesvenain]

0.4 (2017-10-03)
----------------

- Handle when field value is a ComputedAttribute (from an acqproperty)
  [thomasdesvenain]

- Do not dismiss merge if only one UID + data
  [ebrehault]

- Avoid error with field using plone.app.vocabularies
  [sgeulette]

- Do merge action with Manager role to avoid security problems
  [sgeulette]

0.3.1 (2017-02-09)
------------------

- Prevent fatal error when a back reference relation to a duplicated contact
  is out of sync with any actual content.
  [thomasdesvenain]

- Prefer a 400 error than a 500 when user directly access to merge page without accurate params.
  [thomasdesvenain]

0.3.0 (2016-09-23)
------------------

- Merge contacts with data
  [simon-previdente]


0.2 (2015-11-24)
----------------

- Fix plone.protect compliance
  [ebrehault]

- Fix permission: anybody allowed to add contacts must be able to merge
  duplicates
  [ebrehault]


0.1 (2015-06-02)
----------------

- Initial release.
  [tdesvenain]
