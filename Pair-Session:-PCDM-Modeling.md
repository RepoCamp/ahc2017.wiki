### Preliminaries

1. [Hydra Works](https://github.com/projecthydra/hydra-works#hydraworks)
    1. [Model Diagram](https://docs.google.com/drawings/d/1if47TYgEhqDLPh3D0026B_cBLa0BEAOpWPs8AqoQMZE/edit)
    1. [Example Use Case](https://github.com/projecthydra/hydra-works/blob/master/use-cases/conference_event_use_case.md)
1. Fedora Versions
    1. [Currently (4.7.2)](https://wiki.duraspace.org/display/FEDORA471/Versioning)
    1. [Memento (API Spec)](https://fcrepo.github.io/fcrepo-specification/#versioned-resources-ldprv)
1. Ruby RDF
    1. 

### Setup

```sh
git checkout day2/pcdm/start
bundle exec rspec
```

### Step 1: Create a New Work Type for Cover

```sh
bundle exec rails generate hyrax:work MusicalWork/Cover
```