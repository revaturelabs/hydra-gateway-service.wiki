Pivotal Cloud Config
Pre-requisites: 

![config service](https://lh6.googleusercontent.com/-Wygt-zH_BMdvQxSSA2E10aUQ637fjX41hubElwog00DWU6NcabyVJCwh9tCszaeaJEgMy5Rr-_j2585k_bYea-dAOp67gFSZfj69j8=s516)

A private Github or Gitlab repo
The cloud config service from the pivotal marketplace


Configuration:

![pcf cloud config settings](https://lh6.googleusercontent.com/cp08M3hdxzFd0lt6oNhhMo45640GLuAbyUrAWi7GJ-N7dpWQXBlwVTmR0GIazSWqozgGObdLWHrHXg-Av74JM3m6Cs-VmS-1uUS2J1OI=s1134)

Navigate to the settings tab of the config server and toggle the Enter JSON option. 

![https on gitlab](https://lh6.googleusercontent.com/QTVQXrDdUNJvBUdGeyV3PHTnqYFZtXhwhIK1WyYj1JHfvwCVu-YuSOa4RndtulcXreIvzLfUicq00JJHiC3838hopZghn_HnpmLq2UA=s948)

Get your https link from gitlab/github and use it for your uri in the JSON. Then put your username and password in as shown in the above picture, then click update and the config server will update and attempt to connect to the repo. If you click the manage link at the top right, it’ll tell you there whether or not the server is successfully up.
Use:

![yml](https://lh3.googleusercontent.com/UwMOrkO1FRyqzAPVenPSp-8MEXLJ2_P9eHSwR_EGgmGdQb3Nwav3xbfBav7hWeGCrO-15bey_hwD_rMEWsEIGKE9JUjra6EJCHw-tzQ=s752)

Finally, in the bootstrap.yml files of each service simply reference the service name and config server uri as shown above.

To get the config uri, bind an app to it in PCF, then navigate to that bound apps settings and look for the following option:

![env show](https://lh4.googleusercontent.com/04PBW1xAEeejiekbC_AEYeiuOXAwEFRi2-sqQaDhGfOWPk0Ni46CC5egoH2ITmqxlK70TGVPV_ZyKMaVJnbqi495o9Mu-J5ThDoDc6c=s818)

Within the ENV VARS, look for the “p-config-server” portion, there you will find the uri.

![env vars](https://lh6.googleusercontent.com/4vQvab4Bvpbh586wO8dEqYNcnUkiEi6XwJRtTJj4d2UxTnuSY7c-ME81fNW9QtQ39KHFG6P0wRA9NxkNElhkjHuPjNiKLuek9ky4N9o=s634)

On the private repo itself, you simply make .yml files for every service, using the name you specified in the bootstrap and it will now use the config server to find it’s yml.



