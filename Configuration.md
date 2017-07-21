In order to run this script properly, you have to configure it by editing Gophish.ini

The first section is for configuring the Gophish API connexion
- with the Host
- API key

[Gophish]
- gp_host: http://localhost:3333
- api_key: <YOUR KEY HERE>

Then, you have to edit the group section, there's currently two modes for group creation, "random" or "localisation"
They will be explained later in this documentation
you have 3 variables to assign:
- the group creation mode
- the number of groups you want to create
- the absolute path of the CSV you want to import

[Groups]
- attr_grp: 
- Nb_groups: 4
- csvinput: loc

Once the groups section is properly set, we can now moove on to the campaigns section.
here you also have 3 variables:

the first one is use to determine which campaign creation mode you want to use (it will also e explained later)
the second one is the absolute path to your date file 
the last one is the URL of your Gophish tracker


[Campaigns]

- Attr_mod: manuel
- dates_file: dates
- urlph: <YOUR URL HERE>

The next section is used to create the date file that will be used for the campaign creation
[Dates]
- year: YYYY
- month: M
- day: D
;number of campaign/date to create
- nb_cmp: 10
- morning_wave: '10:00:00'
- afternoon_wave: '15:00:00'
; the absolute path for saving the created date file
- date_file:

finally if you want to use @chrismaddalena GoRport, you can specify the path to the script here
[Goreport]
Goreport_path: