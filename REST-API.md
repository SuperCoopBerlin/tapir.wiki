When writing views with Django's standard classes like TemplateView, FormView... we usually don't need to create API endpoints, but when writing interactive pages, usually with React, we do need them. We use the [Django REST framework for that](https://www.django-rest-framework.org/), [drf-spectacular](https://drf-spectacular.readthedocs.io/en/latest/readme.html) to create a schema file from our DRF views automatically, then [openapi-generator-cli](https://openapi-generator.tech/) to create Typescript clients from the schema file. 

## API Views
Use the official DRF docs to learn how to write API views. Check `tapir.welcomedesk.views.SearchMemberForWelcomeDeskView` for a relatively simple example. 

Annotate your view's `get`, `post`, ... methods with `@extend_schema` from `drf-spectacular` to define the inputs and outputs of your view:
- For `get` requests, define the URL parameters with `@extend_schema(parameters=[OpenApiParameter(name="my_parameter", required=True, type=str)])`
- For `post` requests, define a serializer for your request's content and use `@extend_schema(request=MySerializer)`