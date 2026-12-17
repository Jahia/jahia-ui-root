# jahia-ui-root Changelog

## 1.0.0

### Breaking Changes

* Added support for the react-router 6 navigation hooks, such as `useNavigate()`, in UI extensions. This version requires Jahia 8.2.2.0 and app-shell 4.0, or later versions: upgrade them first.

### Bug Fixes

* Added maven.jahia.com to the Maven repositories jahia-ui-root uses to download its dependencies.

* Hide the "What's new" link in the Documentation navigation group when the `whatsNew.display` Jahia setting is set to `false`
