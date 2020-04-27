Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * (main components)
    * `Footer`
 
The following routes, defined in `App`, will render components between `NavBar` and `Footer`.
* /
  * `Home`
* /login
  * `SessionForm`
* /signup
  * `SessionForm
* /recommendation
* /coffees
* /coffees/:coffee-id
* /roasters

* /roasters/:roaster-id
  *`RoasterProfile`
* /my-subscription
  *`UserProfile`
* /onboarding/:question-id
  * `QuestionForm`