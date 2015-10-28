
Specifically, adding a default setting / configuration to the 'editor panel', the panel that displays transcription data.

1) **settings.js** :: add desired property to this file as JSON. RECOMMENDED: add some documentation to the property describing how it is used.

Example: 

``` javascript
/**
 * Configuration properties for the editor panel (transcription display panel)
 * {
 *  'showTools' : TRUE|FALSE,       // show or hide the 'editorTools' (start transcription tool bar)
 *  'position' : 'bottom|right',    // position of the editor panel
 * }
 */
'editorPanelConfig': {
  'showTools' : false,
  'position' : 'right'
}
```
2) **saveController.js** :: you might have to add an entry for this new property into the save controller in order to properly load the new property into the Mirador configuration. The example below will use any user defined configuration from the Mirador constructor and overwrite the default settings.

Example: 

``` javascript
$.SaveController.prototype = {

init: function(config) {
  ...
  if (config.editorPanel) {
    this.currentConfig.editorPanelConfig = config.editorPanelConfig;
  }
  ...
}
```
3) **viewer.js** :: the Mirador object will by default, pass all configurations to the Viewer object. From here, you must add the relevant configuration to the Workspace object _(workspace obj is initialized in Workspace.init)_

Example:

``` javascript
...
this.workspace = new $.Workspace({
    layoutDescription: this.layout.charAt(0) === '{' ? JSON.parse(this.layout) : $.layoutDescriptionFromGridString(this.layout), 
    parent: this, 
    appendTo: this.element.find('.mirador-viewer'),
    editorPanelConfig: _this.editorPanelConfig
});
...
```
4) **workspace.js** :: From the workspace, the configuration must be handed off to each window object as needed. This can be done from the _addWindow_ function. Note, the property can also be added to the _windowConfig_ object passed into this function. This method of directly adding it into the function will mean it is applied to all windows in this Mirador instance, without regard to the source of the new window request.

``` javascript
addWindow: function(windowConfig) {
    ...
    windowConfig.editorPanelConfig = _this.editorPanelConfig;
    ...
```
5) **window.js** :: Each window can have multiple views, or visual representations, of data. Each of these different views must be giving the new configuration property as needed. For example, I have added a new property to the _image view_ from the _toggleImageView_ function. The new property is added to the list of properties given to the view's constructor.

``` javascript
toggleImageView: function(canvasID) {
    this.currentCanvasID = canvasID;
    if (this.focusModules.ImageView === null) {
        this.focusModules.ImageView = new $.ImageView({
            manifest: this.manifest,
            appendTo: this.element.find('.view-container'),
            parent: this,
            windowId: this.id,
            canvasID: canvasID,
            imagesList: this.imagesList,
            osdOptions: this.focusOptions,
            bottomPanelAvailable: this.bottomPanelAvailable,
            annotationLayerAvailable: this.annotationLayerAvailable,
            annotationCreationAvailable: this.annotationCreationAvailable,
            annoEndpointAvailable: this.annoEndpointAvailable,
            annotationState : this.annotationState,
            fullScreenAvailable: this.fullScreenAvailable,
            editorPanelConfig: this.editorPanelConfig
        });
    } else {
        var view = this.focusModules.ImageView;
        view.updateImage(canvasID);
    }
    this.toggleFocus('ImageView', 'ImageView');
}
```

6) **imageview.js** :: In this example, the new configuration property was added to the image view and eventually passed to the editor panel in the HUD. The property must now be passed to the HUD:

``` javascript
init: function() {
    ...
    this.hud = new $.Hud({
        parent: this,
        element: this.element,
        bottomPanelAvailable: this.bottomPanelAvailable,
        windowId: this.windowId,
        annotationLayerAvailable: this.annotationLayerAvailable,
        annotationCreationAvailable: this.annotationCreationAvailable,
        annoEndpointAvailable: this.annoEndpointAvailable,
        fullScreenAvailable : this.fullScreenAvailable,
        editorPanelConfig: this.editorPanelConfig
    }); 
    ...
}
```

7) **hud.js** :: Finally the new property is added to its target, the editor panel.

``` javascript
loadHudComponents: function () {
    new $.EditorPanel({
        windowId: this.windowId,
        appendTo: this.element.parent().parent(), // appending to .view-container
        editorPanelConfig: this.editorPanelConfig
    });
},
```








