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
  * `SessionForm`
* /store
  * `CoffeeIndex`
* /coffees/:coffee-id
  * `CoffeeShow`
* /my-subscription
  * `UserProfile`
* /onboarding/:question_id
  * `OnboardingForm`