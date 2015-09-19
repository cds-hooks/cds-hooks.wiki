This is still a TODO, but we build on the SMART Authorization specifications --
in particular the "Backend Services" specification that enables servers to
establish an authorized connection with no user in the loop. See [SMART Backend
Services](http://docs.smarthealthit.org/authorization/backend-services/) for
details.

Using SMART Backend Services, We describe APIs in two directions: the CDS
Service exposes an API that the EHR consumes, and the EHR exposes an API that
the CDS Service consumes. Ahead of time, OAuth 2.0 client registration occurs
on both sides:

 * EHR registers its JSON Web Key Set URL with the CDS Service, obtaining a `client_id`
 * CDS Service registers its JSON Web Key Set URL with the EHR, obtaining a `client_id`
