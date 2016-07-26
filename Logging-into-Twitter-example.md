We will use the [Twitter module](https://github.com/philwantsfish/shard/blob/master/src/main/scala/fish/philwants/modules/TwitterModule.scala) as an example because there isn't anything unusual about their login process. 


# Prerequisites

Creating a module requires understanding HTML and some proficiency with a HTTP proxy. Before writing any code it is important to understand what we are trying to program. Perform/answer the following steps before developing the module:

* Create a username and password for the website
* Configure a browser to use a proxy tool, such as [Burp Suite](https://portswigger.net/burp/download.html)
* Capture a successful login request and a failed login request
* Determine a difference between the two. Typically this is either a response code or a string
* Send the successful login request with less headers and cookies, and determine the minimal parameters required

With the above steps done writing the module should be straight forward.

# Module development steps

The steps to create a module:
* Setting up blank module and test files
* Add it to the `ModuleFactory`
* Create credentials on the website
* Determine the URI of the login page
* Get initial cookies and login form
* Perform the login
* Check the login

## Creating a blank module and test

Create an object that extends `AbstractModule` in the [modules package[(https://github.com/philwantsfish/shard/tree/master/src/main/scala/fish/philwants/modules)

The `AbstractModule` requires some fields and methods:

```scala
package fish.philwants.modules

import fish.philwants.Credentials

object TwitterModule extends AbstractModule {
  val uri = "https://twitter.com/"
  val moduleName = "Twitter"

  def tryLogin(creds: Credentials): Boolean = {
    true
  }
}
```

Create a test in the module [test directory](https://github.com/philwantsfish/shard/tree/master/src/test/scala/fish/philwants):

```scala
package fish.philwants

class TwitterModuleTest extends FlatSpec with Matchers {
  "Twitter module" should "detect a successful login" in {
    val creds = Credentials(TWITTER_USERNAME, TWITTER_PASSWORD)
    val mod = TwitterModule
    mod.tryLogin(creds) shouldBe true
  }

  it should "detect a failed login" in {
    val creds = Credentials(BAD_USERNAME_EMAIL, BAD_PASSWORD)
    val mod = TwitterModule
    mod.tryLogin(creds) shouldBe false
  }
}
```

The test DSL is provided by [scalatest](http://www.scalatest.org/). The username and password should be added to the [TestCredentials](https://github.com/philwantsfish/shard/blob/master/src/test/scala/fish/philwants/TestCredentials.scala) file.

Confirm the the module and test file are working with `sbt "test-only *TwitterModule`. You should see a test failure!

## Add it to the ModuleFactory

Shard will only use modules that are created in the [ModuleFactory](https://github.com/philwantsfish/shard/blob/master/src/main/scala/fish/philwants/ModuleFactory.scala). THis object just contains a list of module class names. Add the TwitterModule to the list.

## Create credentials on the website

Visit Twitter and create credentials. Never use this tool to test against accounts you do not own. Add the credentials to [TestCredentials](https://github.com/philwantsfish/shard/blob/master/src/test/scala/fish/philwants/TestCredentials.scala) file.

## Determine the URI of the login page

Find the URI to the page with the login form. Twitter has the login form on the landing page `www.twitter.com`, often websites will have the form on `/login`

## Get initial cookies and login form

Send a request to the URI with the login form:

```scala
val resp = get(uri).execute()
```

The `get` API is provided by `AbstractModule` that provides defaults for timeouts and the User-Agent header.

The Shard framework provides 3 ways to parse the login form from the response:
* Use the first form 
* Find the form by id
* Find the form by class

The Twitter login form uses a class. Selecting the form element by class and update the username/password:

```scala
val form = resp.selectForm("form.LoginForm.js-front-signin")
      .update("session[username_or_email]", creds.username)
      .update("session[password]", creds.password)
```

## Perform the login

Using the form and cookies from the previous step try and login. The Twitter login requires a `Content-Type` header of `application/x-www-form-urlencoded`:

```scala
val loginResp = form
      .submit()
      .cookies(resp.cookies())
      .header("Content-Type", "application/x-www-form-urlencoded")
      .followRedirects(false)
      .execute()
```

## Check the login

This require always responds with a 302 redirect. We can check for a successful login by the presence of a string that only occurs during a failure:

```scala
val locationHeader = resp.header("Location")
!locationHeader.contains("login/error?username_or_email")
```

## Testing

That is all. Once the two tests pass the module is ready for a pull request.







