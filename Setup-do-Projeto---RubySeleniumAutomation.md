_**# Setup do Projeto**_

_- Acessar (https://rubyinstaller.org/) e baixar a última versão do installer para seu Sistema Operacional_

_- Baixar em (http://adoxa.altervista.org/ansicon/) a última versão e executar o comando (ex windows: C:\ansi166\x64\ansicon.exe)_

_- Abrir terminal (ex: git dash)_

_- Baixar o projeto em (https://github.com/herbertfilhik/qa-test/tree/herbertqatestecatho)_
   _* git clone (enderecogitssh)_

_- Abrir terminal (ex: no windows é o CMD) e acessar o projeto (RubySeleniumAutomation)_

_- Instalar as gems abaixo ou rodar o comando (bundle install) dentro da pasta (RubySeleniumAutomation):_
*    gem install capybara
*    gem install cucumber
*    gem install geckodriver-helper
*    gem install gherkin
*    gem install rails
*    gem install rake
*    gem install rspec
*    gem install selenium
*    gem install selenium-webdriver

_- Validar se as gems acima foram instaladas com sucesso pelo comando (gem list --local |more)_
   
_- Acessar (\RubySeleniumAutomation) e digitar o comando (cucumber)_

_obs: alterar na linha 14 do arquivo env.rb o path para utilizar o chromedriver baixado_
* ex -->   Selenium::WebDriver::Chrome.driver_path=("C:/teste/chromedriver_win32/chromedriver.exe")_