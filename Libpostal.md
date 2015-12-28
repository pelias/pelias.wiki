# Background
[Libpostal](https://github.com/openvenues/libpostal) is an open source project designed to provide fast, global address expansion and parsing using natural language processing techniques. Unlike several open source address parsing systems which rely explicit patterns and complex regular expressions, libpostal relies on a [trained model]() derived from a corpus of global place names, national address patterns, and different languages terminology. It was created by [Al Barrentine](https://github.com/thatdatabaseguy), initially for the Mapzen [OpenVenues](https://github.com/openvenues) project.

The [primary library](https://github.com/openvenues/libpostal) is written in C, with the [training code](https://github.com/openvenues/libpostal/tree/master/scripts/geodata) written in Python. There are language bindings for [Python](https://github.com/openvenues/libpostal#python-usage) and [NodeJS](https://github.com/openvenues/node-postal).


# Current Issues

## Parse Errors
### Parse issues between ordinals in city names vs post-street ordinals
Example:
> String: 200 N 8th St East Saint Louis

```
IS:

ADDRESS: 200 north 8th street east saint louis
    <200>      <north 8th street east> <saint louis> 
    \___/      \_____________________/ \___________/ 
house_number             road                city     

SHOULD BE
ADDRESS: 200 north 8th street east saint louis

    <200>      <north 8th street> <east saint louis> 
    \___/      \________________/ \________________/ 
house_number          road               city       

```
[North 8th St, East St Louis](https://www.openstreetmap.org/way/22022234#map=18/38.62255/-90.15649)




# Previous Issues
Please move all resolved issues with a date and a link to github commit from which issue is resolved
