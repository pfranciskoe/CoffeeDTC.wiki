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
* /coffees
  * `CoffeeIndex`
* /coffees/:coffee-id
  * `CoffeeProfile`
* /roasters
  * `RoasterIndex`
* /roasters/:roaster-id
  * `RoasterProfile`
* /my-subscription
  * `UserProfile`
* /onboarding/:question
  * `QuestionForm`
* /ratings
  * `RatingForm`