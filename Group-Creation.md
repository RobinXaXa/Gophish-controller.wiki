Basicly, I've setted up two mode for group creation
- Random
- Localisation

For the random group creation you have to submit the most basical form of the CSV:
 exmple:
- first_name,last_name,email,position
- first1,last1,last1@ex.fr,mr
- first2,last2,last2@ex.fr,mme
- first3,last3,last3@ex.fr,mml
(here positon is used a genre)

The script will randomly affect the users to the groups.

The second options is more interesting in my opinion, by adding another row to the csv (localisation) the script is able to organize groups in function of people localisation ( in my experience every company as a location system for it's employee (their desk position as an exemple)

- first_name,last_name,email,position,location
- first1,last1,last1@ex.fr,mr,a
- first2,last2,last2@ex.fr,mme,b
- first3,last3,last3@ex.fr,mml,c

the script will place users in way that there is the less possible users who have the same localisation in the same group.
Also, the groups will be equal in the amount of users.
