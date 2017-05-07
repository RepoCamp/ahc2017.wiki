# Anatomy of a Hyrax Stack

## --MVC-- CMV

A typical Rails application:

```
                route => (/foo)
                    |
                    |
                controller => (foos#new)
                    |
                    |
                  model  => (Foo.new)
                    |
                    |
                   view  => renders HTML form

```