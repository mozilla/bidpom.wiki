Here you can find examples of integrating BIDPOM with Selenium's APIs.

# Selenium RC

## Sign-in

### Example 1

    ...
    selenium.click('id=login')
    from browserid import BrowserID
    browser_id = BrowserID(selenium)
    browser_id.sign_in('testaccount@example.com', 'password')
    assert selenium.is_visible('id=logout')

### Example 2

    ...
    selenium.click('id=login')
    from browserid.pages.rc.sign_in import SignIn
    signin = SignIn(self.selenium, self.timeout)
    signin.email = 'testaccount@example.com'
    signin.click_next()
    signin.password = 'password'
    signin.click_select_email()
    signin.click_sign_in()
    assert selenium.is_visible('id=logout')

# WebDriver

## Sign-in

### Example 1
    ...
    selenium.find_element_by_id('login').click()
    from browserid import BrowserID
    browser_id = BrowserID(selenium)
    browser_id.sign_in('testaccount@example.com', 'password')
    assert selenium.find_element_by_id('logout').is_displayed()

### Example 2

    ...
    selenium.find_element_by_id('login').click()
    from browserid.pages.webdriver.sign_in import SignIn
    signin = SignIn(self.selenium, self.timeout)
    signin.email = 'testaccount@example.com'
    signin.click_next()
    signin.password = 'password'
    signin.click_select_email()
    signin.click_sign_in()
    assert selenium.find_element_by_id('logout').is_displayed()
