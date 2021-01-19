# Files

## config.php
This file is the one that decides the vast majority of what will happen when entering the website. From which social network the user will be able to see, until what type of background are you going to use.

| Variables     | Description   | Values |
| ------------- |:-------------:| -----:|
| $menu_logo    | Decide if you are going to show your logo in the menu | true/false |
| $menu_social_networks | Decide if show or not your social networks | true/false |
| $show_players_online | Decide if show or not the players online | true/false |
| $show_server_ip | Decide if show or not the server ip | true/false |
| $show_server_port | Decide if show or not the server port | true/false |
| $show_store_link | Decide if show or not the store link in menu | true/false |
| $store_link | Write your store link, like BuyCraft |
| $website_backgrund | Choose from a image or color background | image/color |
| $website_background_color | if $website_background is "color" | hex color |
| $website_background_image | if $website_background is "image" | image name |
| $hero_image | if this is true so the background will have a color above him | true/false |

## config.web.php
This file controls a minim part of your website. Is important. It is important do not touch or change the parameters of _**$website_icon** and **$website_logo**_.

### $website_logo and $website_icon
This variables controls the file of your icon and logo of your web page. It is important do not touch or change the parameters of this variables if you dont have knowledge of what you do.

| Variables | Description | Values |
| --------- |:-----------:| ------:|
| $website_name | Choose your website name | string |
| $website_slogan | Choose your website slogan | string |
| $website_lang | Choose your website language | string |
| $mcserver_version | Write your server version | string |
| $mcserver_plt | Write your server platform | java/bedrock |

#### Social Networks
This code is to choose which social network will be shown and which will not. **to prevent them from showing, type 'none'**
you are required to write `https://`

| Social Network | Url | Value |
| -------------- |:---:| -----:|
| $facebook | Url from facebook page | url string |
| $twitter | Url from twitter profile | url string |
| $youtube | Url from youtube channel| url string |
| $instagram | Url from instagram profile | url string |

### config.server.php
This file contains your server data. Like ip, port, etc. This data is important because it controls the apis with which the website works as the connected players

| Variables | Description | Value |
| --------- |:-----------:| -----:|
| $server_ip | Your numeric o alphanumeric server ip | string |
| $server_port | Your server port | int |
| $server_version | Your server version | string |