When I started to read on Ao3, it was directly on my phone. After not so long and too much reading during long nights, I decided to find a way to read on my ereader because my eyes were about to start a riot.

Archive Of Our Own allows people to download fics in various formats. Calibre is a wonderful open-source tool to manage your e-books and upload them on your ereader. It supports different models like Kindle or Kobo. I think the procedure is likely same for most of the ereaders.
But for Kobo, I will be able to offer advanced customization options 'cause I have a Kobo Sage, I know how to write python and too many ideas about how to use Calibre. I think I will create a file dedicated to Kobo. This guide is already more than 1K words.

Why a guide? Well, neither of these actions is difficult but if you're not natural with computer, It can be a little discouraging. You don't need to be an expert: just know how to install software and copy-paste a link. I won't judge on this last point, I've never been able to teach to my aunt how to do a damn copy-paste.
Also, back when I started with Ao3 and Calibre, I really could have used a guide like this.

# How to install Calibre?

Go here (https://calibre-ebook.com/download), choose the type of your computer then download the lastest version.

# Plugin list to use with Calibre
Like numerous open-source software, Calibre supports plugins. Here is the list of plugins you need: 

| Plugin name    | Awesome reason to use it                                                                                                                                                                                              |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| FanFicFare     | Can download a story from an url.<br>Can download new chapters into an existing epub when update is available.<br>Various website are supported.<br>Can be combined with other plugin to make awesome customizations. |
| CountPages     | Count pages and words in a fic and put the value in custom columns.<br>Can be plugged with the use of FanFicFare                                                                                                      |
| Generate Cover | Very powerful: it allows you to generate easily a cover for the fic. I<br>Example : if FanFicFare find an image in the fic while downloading it, you can set the plugin to use it as a cover image.                   |
| EpubMerge      | Merge together multiple fic in one anthology epub. Nice thing when you want to group one shots of a series.                                                                                                           |
Only FanFicFare is truly mandatory. The three others are here to help you fine-tune your UX experience.

# How to install a plugin?

1. Click on Preferences > Advanced > Plugins

![Pasted image 20250509134417](https://github.com/user-attachments/assets/8bc68447-aca1-4c27-ac11-250a83af9c40)

2. Click on Get new plugins

![Pasted image 20250601174130](https://github.com/user-attachments/assets/6be45ae9-4f74-4019-a702-833ed7a4acec)

3. Type the name of the plugin in field "Filter by name" then click on the plugin and finally click on the button Install

![Pasted image 20250601174321](https://github.com/user-attachments/assets/bc2a2a21-032b-4791-9f50-a454e9614755)

Calibre will need a restart. You can install all the plugins then restart once or restart after each installation. The choose is yours.

## FanFicFare - Configuration
### personal.ini

Fair warning: this is gonna to be the least user-friendly part. 

Ao3’s servers are painful to use with Calibre and FanFicFare. Error 523 is a pretty common error and will prevent you to download fic or update.

This is the parameters I use for Archive of your own and why:

| Parameters     | Value type | Value | Description                                                                                                                                                              |
| -------------- | ---------- | ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| is_adult       | Boolean    | true  | Allow to don't have to answer yes in the popup asking you if you're an adult.<br>Don't use it if you are not an adult.<br>                                               |
| remove_empty_p | Boolean    | true  | Removes line breaks that some authors seem to abuse.<br>On one fic, this option cut more than 200 pages of line break.<br>Note: it will only suppress all the `<p></p>`. |
How to edit the personal.ini file? 

![Pasted image 20250601175926](https://github.com/user-attachments/assets/34bbea8d-ebe7-4e63-b549-6d8e7cc7406f)

You can copy this into the personal.ini like the screenshot:

``` yaml
[www.archiveofourown.org]
is_adult:true
remove_empty_p: true
```

![Pasted image 20250601180129](https://github.com/user-attachments/assets/75021577-32b5-43e4-8e57-52be3976ba11)

#### Mirror sites

Since the beginning of the year 2025, servers of AO3 started having issues. JimmXinu, FanFicFare's maintainer, came with a simply workaround: mirror sites.

A mirror site is an exact copy of a website. It helps with reducing traffic on the main site and providing access if the original is down or blocked.

JimmXinu find that 2 mirror sites can work with FanFicShare:
* archive.transformativeworks.org
* archiveofourown.gay

You cannot logging on the first one. That means that user-restricted stories cannot be downloaded with that one.

archiveofourown.gay allows login and seems to be the best workaround.
To use it, simply add this into `personal.ini` after [www.archiveofourown.org]

``` yaml
use_archiveofourown_gay:true
username:
password:
```

### FanFicFare - Calibre cover

Some stories on Ao3 have their cover include in the first chapter. The following configuration will allow you to use by default the image find into it as a cover.

![image](https://github.com/user-attachments/assets/f584e445-bca8-4de6-a2e4-23136130a22a)

### FanFicFare - Standard Columns

![image](https://github.com/user-attachments/assets/e9116085-6074-40bf-a9db-4fc8770e3326)

Nothing special here. If your ereader is a Kobo, I would recommend to check "New only" for the Author(s) column. Kobo find epub by fic and author's name. If the name of the author change, the file will be uploaded again and you will loose your annotation, progression and reading stats.

### FanFicFare - Custom Columns

Calibre allows you to add custom columns and you can use them to stock various informations.

Here some examples of my custom columns:

![image](https://github.com/user-attachments/assets/5f39685d-d336-458c-97be-400265f74412)

To add a custom column, check the chapter for the configuration of CountPages.

## CountPages - Configuration

If you don't care about numbers, feel free to skip this section.

First thing, you need to add two columns : 
1. Click on Preferences > Interface > Add your own columns

![Pasted image 20250601180814](https://github.com/user-attachments/assets/4a00a7cc-ae39-4b8a-9ad5-debf90d240f8)

2. Click on the big green cross

![Pasted image 20250601181029](https://github.com/user-attachments/assets/3aca99db-f588-483d-a4fb-389c34c21ba3)

3. Complete the field like this then click on OK:

![Pasted image 20250601181014](https://github.com/user-attachments/assets/085c1a4a-d4e1-4acb-bdeb-53ec8869f93e)

4. Calibre will ask you to restart. Refuse. With the same steps, we're going to add the column for the page count. This time when Calibre ask to restart, accept.

Columns are now created. You can configure CountPages:
1. Open Count Pages configuration

![Pasted image 20250601181524](https://github.com/user-attachments/assets/f826ba06-8b91-41c4-bdf1-0fab89f7b2e5)

2. Select your columns in the selection fields

![Pasted image 20250601181705](https://github.com/user-attachments/assets/79cc252c-efef-428c-ba44-b620cc104bbe)

3. Then click on OK

Finally, you can configure FanFicFare to update them with CountPages while downloading or updating a fic:
1. Open FanFicFare configuration

![Pasted image 20250601181314](https://github.com/user-attachments/assets/083ddd1d-2a98-476e-a9d6-95d0900eb279)

2. Select Count Pages tab
3. Check Page count and Word count

# How to get a fic and upload it on your ereader

Welcome in the easiest part of this guide. After all this set-up, you can now download fics and upload them on your ereader.
## Download a fic with FanFicFare for the first time

Steps:
1. In your browser, open the fic you want to download.
2. Open the FanFicFare menu.
3. Select Download from URLs.
4. In the window, paste the url of the fic.
5. Click on OK..

Note: I describe steps for one fic but you can paste as many URLs that you want in the window.

FanFicFare will be idle a few seconds (around 15 seconds per link). Then a notification will appear asking if it must proceed with updating your library. The answer is Yes.

![Pasted image 20250601183207](https://github.com/user-attachments/assets/5677970f-54cc-487f-bef4-73d5eae1fc57)

The fic will appear in your library!

If you have configured Count Pages, a second notification will appear. Click on yes.

## Upload a fic when a new chapter is available

Easy: 
1. Select the fic in your library
2. Open FanFicFare menu and select Update Existing FanFiction Books
3. I recommend the option "Update EPUB if New Chapters"
4. Then click OK

![Pasted image 20250601183603](https://github.com/user-attachments/assets/b7e78993-b325-4c04-a8c8-58243f7f765a)

Note: Like the previous section, I describe procedure for one fic but you can select as many fics as you want.

FanFicFare will be idle a few seconds (still around 15 seconds per link). Then a notification will appear asking if it must proceed with updating your library. The answer is Yes.

![Pasted image 20250601183207](https://github.com/user-attachments/assets/9700911d-bfa0-480f-8c42-430ceb7a4cec)


If you have configured Count Pages, a second notification will appear for updating words and pages count. Click on yes.

## Transfer an ebook on your ereader

Plug your ereader on your computer. Calibre will detect it and a new menu "Sent to device" will appear. 

![Pasted image 20250601205136](https://github.com/user-attachments/assets/d66b47ed-5c2a-4fcb-9eb7-2c5167cae04c)

Step:
1. Select the fics you want to send on your ereader.
2. Click on the button "Send to device"
3. When upload is over, remember to "Eject device" before unplug your ereader.

![Pasted image 20250601205249](https://github.com/user-attachments/assets/588ff81e-e377-4073-934e-2ec208d81a16)

Et voilà !

# Going a bit further

This whole configuration is the minimal required to upload fic on your ereader — well, Count Pages is already a bit overkill but sometimes I can't help myself...

If you're like me and you care about having the perfect UX with plenty data and customization... Here are some ideas to explore:
* You can add a column to note whether you’ve subscribed to notifications for a fic. With a column yes/no, it will appear with a checkmark or a cross. Easy to read at a glance..

![Pasted image 20250601212500](https://github.com/user-attachments/assets/8ed17f8e-0d0c-4847-8eb3-99298e4c2b4a)

* You can add a column to note who recommended the fic.
* You can add a custom column and configure FanFicFare to update it while retrieving the fic’s metadata. That way, I can easily see the fic’s status (completed or in progress).
