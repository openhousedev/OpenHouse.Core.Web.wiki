A number of re-usable components are available in OpenHouse Core:

## Property Picker
### Description
The property picker component allows for any field within the application to search all properties available in the system using the property picker modal popup:

![Property Picker Input](https://i.ibb.co/74CT0RH/Property-Picker2.png)
![Property Picker Search](https://i.ibb.co/x11Jmh5/Property-Picket.png)

### Usage
**Pre-requisites**

The PropertyPicker View Component must be imported into the required view cshtml using:
`@await Html.PartialAsync("~/Views/Properties/_PropertySelector.cshtml")`

**Input**
To create an instance of the property picker, use the below syntax:
`<div class="form-row">\
                <div class="form-group col-md-2">\
                    <input type="text" readonly="readonly" asp-for="propertyId" id="selectedPropertyId" class="form-control" />\
                </div>\
                <div class="form-group col-md-8">\
                    <div class="input-group">\
                        @*Property Search input*@
                        <input type="text" readonly="readonly" class="form-control" id="selectedPropertyDisplay" />
                        <div class="input-group-append">
                            <a class="btn btn-light btn-sm rounded-right" onclick="openPropertySeach('#selectedPropertyId', '#selectedPropertyDisplay');">Select</a>
                        </div>
                        <span asp-validation-for="propertyId" class="text-danger w-100"></span>
                    </div>
                </div>
            </div>`

**Parameters**
`#selectedPropertyId` - The field with which to populate and display the chosen Property ID
`#selectedPropertyDisplay` - The field with which to populate and display the chosen Property Address

## Person Picker
### Description

### Usage

## User Picker
### Description

### Usage

## Alert View
### Description

### Usage