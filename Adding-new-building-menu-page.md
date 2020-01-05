# Adding new pages to building menu
 1. Go to `Content/PlayerBuildingSystem/Blueprints/BuildingBlueprints/Other/E_SegmentType.uasset` and add new type to enum, that is named like page you want to add
2. Create widget that represents that menu page<br/>
 **Important**: Page must be copy of `BuildingMenu` or child of `MasterRadialMenu` for best experience
3. Go to `MasterRadialMenu` class and open `Select Segment` macro

4. if step _1_ went without problems swith `E_SegmentType` should include your name of the page you need

5. Create this, but replace `Menu` with class that you need ![menu widget creation](bp_1.pnghttps://github.com/CreativeMetalCat/WikiPictures/blob/master/bp_1.png)


