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


### Does not handle address + PO Box combination
Example:
```
In [10]:

example = "1201 BROAD ST E PO BOX 1001 FALLS CHURCH VA 22062-1001"
​
for expanded in expand_address(example):
    parsed = parse_address(expanded)
    print("ADDRESS: %s" %expanded)
    parsed_pprint(parsed)
    print("\n")
ADDRESS: 1201 broad saint east p.o. box 1001 falls church virginia 22062-1001
    <1201>      <broad saint east p.o.>   <box>        <1001>      <falls church> <virginia> <22062-1001> 
    \____/      \_____________________/   \___/        \____/      \____________/ \________/ \__________/ 
house_number             road          postcode  house_number        city         state        postcode    


ADDRESS: 1201 broad saint east p.o. box 1001 falls church va 22062-1001
    <1201>      <broad saint east p.o.>   <box>        <1001>      <falls church>  <va>   <22062-1001> 
    \____/      \_____________________/   \___/        \____/      \____________/  \__/   \__________/ 
house_number             road          postcode  house_number        city     state       postcode    


ADDRESS: 1201 broad saint east p.o. box 1001 falls church vale 22062-1001
    <1201>      <broad saint east p.o.>   <box>        <1001>      <falls church>      <vale>       <22062-1001> 
    \____/      \_____________________/   \___/        \____/      \____________/      \____/       \__________/ 
house_number             road          postcode  house_number        city     state_district       postcode    


ADDRESS: 1201 broad saint e p.o. box 1001 falls church virginia 22062-1001
    <1201>      <broad> <saint e> <p.o.>   <box 1001>    <falls church> <virginia> <22062-1001> 
    \____/      \_____/ \_______/ \____/   \________/    \____________/ \________/ \__________/ 
house_number     road      house   road  house_number        city         state        city    


ADDRESS: 1201 broad saint e p.o. box 1001 falls church va 22062-1001
    <1201>      <broad> <saint e> <p.o.>   <box 1001>    <falls church>  <va>   <22062-1001> 
    \____/      \_____/ \_______/ \____/   \________/    \____________/  \__/   \__________/ 
house_number     road      house   road  house_number        city     state       city    


ADDRESS: 1201 broad saint e p.o. box 1001 falls church vale 22062-1001
    <1201>      <broad> <saint e> <p.o.>   <box 1001>    <falls church> <vale 22062-1001> 
    \____/      \_____/ \_______/ \____/   \________/    \____________/ \_______________/ 
house_number     road      house   road  house_number        city             road       


ADDRESS: 1201 broad street east p.o. box 1001 falls church virginia 22062-1001
    <1201>      <broad street east p.o.>   <box>        <1001>      <falls church> <virginia> <22062-1001> 
    \____/      \______________________/   \___/        \____/      \____________/ \________/ \__________/ 
house_number             road          postcode  house_number        city         state        postcode    


ADDRESS: 1201 broad street e p.o. box 1001 falls church virginia 22062-1001
    <1201>      <broad street e p.o.>   <box 1001>    <falls church> <virginia> <22062-1001> 
    \____/      \___________________/   \________/    \____________/ \________/ \__________/ 
house_number            road         house_number        city         state        postcode    


ADDRESS: 1201 broad street e p.o. box 1001 falls church va 22062-1001
    <1201>      <broad street e p.o.>   <box 1001>    <falls church>  <va>   <22062-1001> 
    \____/      \___________________/   \________/    \____________/  \__/   \__________/ 
house_number            road         house_number        city     state       postcode    


ADDRESS: 1201 broad street e p.o. box 1001 falls church vale 22062-1001
    <1201>      <broad street e p.o.>   <box 1001>    <falls church>      <vale>       <22062-1001> 
    \____/      \___________________/   \________/    \____________/      \____/       \__________/ 
house_number            road         house_number        city     state_district       postcode    
```

Used for folks who bulk sanitize addresses through the library / geocoder


# Previous Issues
Please move all resolved issues with a date and a link to github commit from which issue is resolved


# Open Questions
## Model Consistency
How to ensure that a model is going to be the same across all builds for a release (e.g. an extra API machine gets added, what model does it get?)

Right now Al controls the model. How can we ensure this is versioned?