PowerApps Readme File


### Screen: homeScreen
Properties:
  Fill: =RGBA(255, 255, 255, 1)  # Sets the background color to white.
  LoadingSpinnerColor: =RGBA(0, 120, 212, 1)  # Sets the spinner color to a blue shade.

### Container6: Main Vertical Layout Container
Control: GroupContainer@1.3.0
Variant: AutoLayout
Properties:
  Height: =Parent.Height  # Takes full height of the screen.
  LayoutDirection: =LayoutDirection.Vertical  # Stacks children vertically.
  Width: =Parent.Width  # Takes full width of the screen.

### ComboboxCanvas1: Dropdown to Select a Req
Control: ComboBox@0.0.51
Properties:
  Items: =Req_Query  # Populates dropdown with items from Req_Query data source.

  ### Req1: Data Field inside ComboBox
  Control: ComboBoxDataField@1.5.0
  Variant: textualColumn
  IsLocked: true  # Prevents user from editing this field.
  Properties:
    FieldDisplayName: ="Req"  # Label shown to users.
    FieldName: ="Req"  # Field used for data binding.
    FieldType: ="s"  # Indicates a string type.
    Order: =2  # Display order in the ComboBox.

### Gallery5: Vertical Gallery Showing Distinct Req Values
Control: Gallery@2.15.0
Variant: BrowseLayout_Vertical_TwoTextOneImageVariant_ver5.0
Properties:
  BorderColor: =RGBA(245, 245, 245, 1)  # Light gray border.
  FillPortions: =2
  Items: =Distinct(Filter(Actuals,ComboboxCanvas1.Selected.Req=REQ),REQ)  # Filters Actuals table by selected Req and returns distinct REQ values.
  LayoutMinHeight: =150
  TemplateSize: =100

  ### TxtReq: Displays Req Name
  Control: Text@0.0.51
  Properties:
    Align: ='TextCanvas.Align'.Center
    Height: =Parent.TemplateHeight
    PaddingBottom: =10
    PaddingLeft: =10
    PaddingRight: =10
    PaddingTop: =10
    Text: =ThisItem.Value  # Displays the Req value.
    VerticalAlign: =VerticalAlign.Middle
    Width: =200

  ### Gallery6: Horizontal Gallery for Actuals
  Control: Gallery@2.15.0
  Variant: BrowseLayout_Horizontal_TwoTextOneImageVariant_ver5.0
  Properties:
    BorderColor: =RGBA(245, 245, 245, 1)
    Height: =Parent.TemplateHeight
    Items: =Sort(Filter(Actuals,ThisItem.Value=REQ),'Posting Date',SortOrder.Ascending)  # Filters Actuals for current Req and sorts by Posting Date.
    TemplateSize: =100
    Width: =CountRows(Filter(Actuals,ComboboxCanvas1.Selected.Req=REQ))*100  # Dynamically sets width based on number of records.
    X: =TxtReq.Width  # Positions it next to TxtReq.

    ### TextCanvas2: Actual Value
    Control: Text@0.0.51
    Properties:
      Align: ='TextCanvas.Align'.Center
      Fill: =RGBA(214, 221, 224, 1)
      Height: =Parent.TemplateHeight-40
      Text: =ThisItem.'Actual Value'
      VerticalAlign: =VerticalAlign.Middle
      Width: =Parent.TemplateWidth
      Y: =40  # Positioned below the date.

    ### TextCanvas3: Posting Date
    Control: Text@0.0.51
    Properties:
      Align: ='TextCanvas.Align'.Center
      Height: =40
      Size: =16
      Text: =Text(ThisItem.'Posting Date',"mmm-yy")  # Formats date as "Jan-25"
      VerticalAlign: =VerticalAlign.Middle
      Weight: ='TextCanvas.Weight'.Bold
      Width: =Parent.TemplateWidth

  ### Gallery2: Horizontal Gallery for Forecasts
  Control: Gallery@2.15.0
  Variant: BrowseLayout_Horizontal_TwoTextOneImageVariant_ver5.0
  Properties:
    BorderColor: =RGBA(245, 245, 245, 1)
    Height: =100
    Items: =Sort(Filter(Forecast,ComboboxCanvas1.Selected.Req=REQ),Month,SortOrder.Ascending)  # Filters Forecast table by selected Req and sorts by Month.
    ShowScrollbar: =false
    TemplateSize: =100
    Width: =Parent.TemplateWidth-(Gallery6.Width+TxtReq.Width)
    X: =Gallery6.Width+TxtReq.Width  # Positioned to the right of Gallery6.

    ### TextCanvas4_1: Forecast Month
    Control: Text@0.0.51
    Properties:
      Align: ='TextCanvas.Align'.Center
      Height: =40
      Size: =16
      Text: =Text(ThisItem.Month,"mmm-yy")  # Formats month.
      VerticalAlign: =VerticalAlign.Middle
      Weight: ='TextCanvas.Weight'.Bold
      Width: =Parent.TemplateWidth

    ### TextInputCanvas2: Editable Forecast Value
    Control: TextInput@0.0.54
    Properties:
      Height: =Parent.TemplateHeight-40
      OnChange: =Patch(Forecast,{'Forecast Value':Self.Value})  # Updates Forecast table with new value when changed.
      Value: =ThisItem.'Forecast Value'
      Width: =100
      Y: =40  # Positioned below the month label.
