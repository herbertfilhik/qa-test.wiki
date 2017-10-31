Setup do Projeto

- Acessar (https://rubyinstaller.org/) e baixar a última versão do installer para seu Sistema Operacional

- Baixar em (http://adoxa.altervista.org/ansicon/) a última versão e executar o comando (ex windows: C:\ansi166\x64\ansicon.exe)

- Abrir terminal (ex: git dash)

- Baixar o projeto em (https://github.com/herbertfilhik/qa-test/tree/herbertqatestecatho)
   * git clone (enderecogitssh)

- Abrir terminal (ex: no windows é o CMD) e acessar o projeto (RubySeleniumAutomation)

- Instalar as gems abaixo ou rodar o comando (bundle install) dentro da pasta (RubySeleniumAutomation):
*    gem install capybara
*    gem install cucumber
*    gem install geckodriver-helper
*    gem install gherkin 
*    gem install rails
*    gem install rake 
*    gem install rspec
*    gem install selenium
*    gem install selenium-webdriver 

- Validar se as gems acima foram instaladas com sucesso pelo comando (gem list --local |more)
   
- Acessar (\RubySeleniumAutomation) e digitar o comando (cucumber)

obs: alterar na linha 14 do arquivo env.rb o path para utilizar o chromedriver baixado
ex -->   Selenium::WebDriver::Chrome.driver_path=("C:/teste/chromedriver_win32/chromedriver.exe")