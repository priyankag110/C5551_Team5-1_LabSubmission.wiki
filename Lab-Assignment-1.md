![](https://github.com/priyankag110/C5551_Team5-1_LabSubmission/blob/master/Lab1/images/knowledgegraph.png)

* ## Team 5-1

#### Student Name: Priyanka Gaikwad ( Class id 13)


#### Partner Name: Tejaswi Ayyadapu ( Class id 3)


* ## Problem Statement:

    Create the Web application using Angular JS and Bootstrap Framework with following requirements fulfilled.
    Mentioned below are the requirements in details with approach taken:


* ## Requirement 1:
    
 **Login and Register Pages**

Create Login to your application using Social login by using any of the OAuth 2.0 Service from Gmail:

Created Gmail Client ID and API Key for Gmail Login to start Login process for our application:

All the documentation required to get API key and Id can be found at following link:

[Google API Documentation](https://developers.google.com/identity/protocols/OAuth2)

The authorization sequence begins when your application redirects a browser to a Google URL; the URL includes query parameters that indicate the type of access being requested. Google handles the user authentication, session selection, and user consent. The following picture gives overall idea about process:

![](https://github.com/priyankag110/C5551_Team5-1_LabSubmission/blob/master/Lab1/images/OAuth_API.PNG)

```
<script>
    function onSuccess(googleUser) {
        console.log('Logged in as: ' + googleUser.getBasicProfile().getName());
        alert('Logged in as: ' + googleUser.getBasicProfile().getName());
        var str = window.location.href;
        str = str.substr(0, str.lastIndexOf("\\"));
        window.location.href=str;
    }
    function onFailure(error) {
        console.log(error);
    }
    function renderButton() {
        gapi.signin2.render('my-signin2', {
            'scope': 'profile email',
            'width': 240,
            'height': 50,
            'longtitle': true,
            'theme': 'dark',
            'onsuccess': onSuccess,
            'onfailure': onFailure
        });
    }
</script>

```

**User Interface to User:**

User can view Login(For existing Users),Register (New Users) and Login via Gmail option on Home screen as follows:

![Home Page](https://github.com/priyankag110/C5551_Team5-1_LabSubmission/blob/master/Lab1/images/LoginPage.PNG)

After clicking on Login via Gmail button, User is redirected to his Gmail login screen:

![Gmail](https://github.com/priyankag110/C5551_Team5-1_LabSubmission/blob/master/Lab1/images/OAuth.PNG)

## Register Page:

![Register Page](https://github.com/priyankag110/C5551_Team5-1_LabSubmission/blob/master/Lab1/images/RegisterPage.PNG)

```
angular
        .module('app')
        .controller('LoginController', LoginController);

    LoginController.$inject = ['$location', 'AuthenticationService', 'FlashService'];
    function LoginController($location, AuthenticationService, FlashService) {
        var vm = this;

        vm.login = login;

        (function initController() {
            // reset login status
            AuthenticationService.ClearCredentials();
        })();

        function login() {
            alert('hi');
            vm.dataLoading = true;
            AuthenticationService.Login(vm.username, vm.password, function (response) {
                if (response.success) {
                    AuthenticationService.SetCredentials(vm.username, vm.password);
                    $location.path('/');
                } else {
                    FlashService.Error(response.message);
                    vm.dataLoading = false;
                }

```

**Local Storage:**

![Local Storage](https://github.com/priyankag110/C5551_Team5-1_LabSubmission/blob/master/Lab1/images/LocalStorage.PNG)

HTML5 introduces the localStorage attribute which would be used to access a page's local storage area without no time limit and this local storage will be available whenever you would use that page.

```
$scope.login = function(loginForm){
    localStorage.setItem('myVal',true);
    console.log(loginForm);
    var user = JSON.parse(localStorage.getItem('user'));
    if(loginForm == undefined){
      $scope.errorMessage = "Inavlid Email ID or Password";
    }else if(loginForm.eMail == user.eMail && loginForm.pwd == user.pwd){
      console.log("Login Successful");
      document.getElementsByClassName('navStyle')[0].style.display="block";
      $location.path("/homepage");
    }else {
      $scope.errorMessage = "Inavlid Email ID or Password";
    }
  }

```

Local storage setItem() adds key and value to local storage,

