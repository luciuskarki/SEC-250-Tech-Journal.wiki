## File Upload

1.

<img width="810" height="379" alt="{7573C891-887C-47BD-B377-9485AF6B044A}" src="https://github.com/user-attachments/assets/fc7cc4af-61e2-4bbc-abcf-e05e012ff2ab" />

2.

<img width="1208" height="305" alt="{513BB287-A20F-469C-8049-9304982CD611}" src="https://github.com/user-attachments/assets/8cdd2a42-8a38-4deb-9624-9b33b09fded8" />

3.

<img width="533" height="209" alt="{C901782D-350E-4906-B874-474E73D7E1D9}" src="https://github.com/user-attachments/assets/ff46080c-48cd-4b9f-b61b-56559b50f3bd" />

4.

<img width="817" height="110" alt="{9F96D074-D171-40F0-A901-F267D81111D5}" src="https://github.com/user-attachments/assets/5d8e4ce0-9cc4-4195-bc52-64e36973ed77" />

5.

<img width="577" height="273" alt="{B9C560EF-84D1-4441-852A-40CAE6D6C736}" src="https://github.com/user-attachments/assets/bab7d3de-ee4a-4c72-b223-4926856df908" />

For this one, all that had to be done was create an HTML file to be uploaded. Because the file is hosted on the website domain, it has access to all the information the website has. For fixing this, what needs to happen is hosting the file uploaded separate from the website itself so it can't access all the information from the website.

## reflected xss

<img width="633" height="233" alt="{643D74BE-913F-4468-9849-AD9C52BEB744}" src="https://github.com/user-attachments/assets/c10b2c2a-deae-4354-bf8c-d97d1bd7ac19" />

The problem with this is that it does not escape userinput when displaying an error message. It takes what the user entered and puts it into a div and then displays it. Putting script tags and then making an error pop up will allow us to execute script on the error page. To fix this what needs to happen is to just use the text of what the user entered, and strip it of all the ability to do HTML things.

## Stored xss
1.

<img width="752" height="352" alt="{95309204-72F1-4C52-A7C6-16D0AA238E46}" src="https://github.com/user-attachments/assets/841dacc9-72ad-4626-b307-35168e5e77c5" />

2.

<img width="808" height="452" alt="{09ECB345-50AB-43B2-9DD7-2267645CF659}" src="https://github.com/user-attachments/assets/eba1924f-60b9-40a3-a837-95fea4d9d0d0" />

For this one, the user must mess around with how snippets are posted. My code works because when sanitizing, their code does not catch onmouseover events. To fix this, the sanitation of input must be more thorough and robust to catch these scripting attacks.

## Stored XSS via HTML Attribute

<img width="646" height="377" alt="{24FB31A6-C967-4C95-9B07-882FB0E16012}" src="https://github.com/user-attachments/assets/65f60d0e-bc3f-4133-9fec-1f1ac94fa690" />

For this one I had to look at the exploit, I could not figure out how to do it but I knew I needed to do something with the quotes. The reason this works is that the code only checks for double quotes and not single quotes, and the activity rightfully tells you to look at the documentation of the libraries you are using! For fixing this, the escaping needs to be done on both single and double quotes.

## Stored XXS via AJAX

<img width="548" height="298" alt="{B276DE4F-3C25-4D17-AA08-928B4D4C0ACB}" src="https://github.com/user-attachments/assets/abc3d73f-c309-405e-8ca3-b69865a6f16f" />

I had to look at the answer for this one, I had no idea what I needed to do. I never would have guessed span needed to be used. The HTML wasn't being sanitized and that is what would help fix this problem. Also eliminating the dependency on the eval function by using the JSON parser is necessary to improve security. 

## Reflected XXS via AJAX

1.

<img width="634" height="238" alt="{F865A7B0-07E5-4AB9-BE7B-34EC02F2D173}" src="https://github.com/user-attachments/assets/fdefc864-4f06-47a7-a3dc-7be471ef538d" />

2.

<img width="552" height="216" alt="{67024F34-8A61-4EE1-AC9B-3960BCE7CA57}" src="https://github.com/user-attachments/assets/69bb1d8c-267e-4757-96f5-3e9bf47d4a7d" />

The problem with this one is that it does not require a certain type of input, so you can shove some html into the userID and that gets run. The html gets run and your script will execute. If you set the content type and the character set then you should be good.

## Elevation of Privilege

<img width="476" height="92" alt="{3FFC6EF1-17F2-4AAA-A596-31F11D52F60B}" src="https://github.com/user-attachments/assets/5e76f929-91a3-4b0d-a264-2bf328d8cb17" />

<img width="514" height="79" alt="{97002E42-463B-4D86-8962-60822FE927D6}" src="https://github.com/user-attachments/assets/2b6ce69d-f9d1-442e-9c14-06aec646c3eb" />

For this you have to trick Gruyere into thinking that we updated our account, like the hint says. To do this, we had to update the isadmin cookie to be true, so we used the saveprofile action that was in the edit profile code. This gives us the clearance to have the admin cookie, then we have to log out to refresh the real cookie. There is no validation of requests to see if they should be restricted or not, which is why we are able to do this action. To fix this, validate requests.

## Cookie manipulation

<img width="522" height="339" alt="{655A05E5-D686-4D6D-9618-2388AE5AD745}" src="https://github.com/user-attachments/assets/79c59252-8883-4afb-8734-a73ca1863ca5" />

<img width="540" height="82" alt="{2399139D-B251-49F8-9A0E-26DCA3ABAB53}" src="https://github.com/user-attachments/assets/800a0a9e-a5f7-4465-a56a-c88d75b709e2" />

You have to put all the cookie information in as the username, it'll pick it up and give you admin perms. This is because the cookie parsing code is not very rigid and it allows us to mess with it. What needs to happen is to escape the username input and make the cookie code more strict on what is a cookie. Also encrypting cookies is a good idea too.

## additional challenge

<img width="599" height="224" alt="{48D8E1D4-0FF8-4D09-AA8A-D248FA1B5827}" src="https://github.com/user-attachments/assets/ab8121b4-1d6b-4f1c-98b7-613a1baa31fe" />

<img width="554" height="160" alt="{7AB3ADEA-98D4-4513-BBA5-FD95D436FCE5}" src="https://github.com/user-attachments/assets/f5433a78-e3e8-44bb-b494-cb2a8caa691d" />

All you gotta do is type it out in the browser. The website text box is what limits you not the actual account creation code. This is the only one I did not need a hint for!! To solve this, it is the same as above, but also done on the server side and not just the client side.

## Cross site request forgery challenge

<img width="849" height="406" alt="{A992E78D-E07B-4B45-82D7-BB89763BD4EA}" src="https://github.com/user-attachments/assets/346dd07a-f37d-4416-9c85-e5a4302ff127" />

<img width="868" height="188" alt="{4DDF0139-3541-46F7-892C-0B4A7642B082}" src="https://github.com/user-attachments/assets/a3ffca79-90c6-477c-b634-ae7d508254b9" />

<img width="865" height="284" alt="{FB92EF40-0712-4246-A543-D8DAACD82362}" src="https://github.com/user-attachments/assets/d2c5c7de-ee0a-4588-9512-57323d6e00c2" />

To do this, I made a link which deletes the first post in a users snippets. What needs to be done to fix this is to issue a token for the deletion. This then needs to be checked as well as the cookie of the user to make sure that they are authorized to perform this action.
