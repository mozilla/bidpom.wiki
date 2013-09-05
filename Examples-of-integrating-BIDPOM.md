Here you can find examples of integrating BIDPOM with Selenium.

# Sign-in

## Example 1
### Sign in with username and password via the helper method
    ...
    selenium.find_element_by_id('login').click()
    from browserid import BrowserID
    browser_id = BrowserID(selenium)
    browser_id.sign_in('testaccount@example.com', 'password')
    assert selenium.find_element_by_id('logout').is_displayed()

## Example 2
### Sign in with username and password using page objects
    ...
    selenium.find_element_by_id('login').click()
    from browserid.pages.sign_in import SignIn
    signin = SignIn(self.selenium, self.timeout)
    signin.email = 'testaccount@example.com'
    signin.click_next()
    signin.password = 'password'
    signin.click_sign_in()
    assert selenium.find_element_by_id('logout').is_displayed()

## Example 3
### Sign in a returning user via the helper method
    ...
    selenium.find_element_by_id('login').click()
    from browserid import BrowserID
    browser_id = BrowserID(selenium)
    browser_id.sign_in()
    assert selenium.find_element_by_id('logout').is_displayed()
