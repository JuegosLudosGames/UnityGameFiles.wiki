# Cutscene setup
Copy the _CutSceneTriggerable_ prefab into the scene
* This object is triggerable and can be triggered using a Trigger Object
* Do not change the settings in the Playable Director Component

Add Timelines into the Timeline list in the PreSceneCutsceneTriggerable component
* To edit the timelines put the timeline into the PlayableDirector component.
* Ensure that the Playable object in PlayableDirector is set to none otherwise it may not work properly

Custom Tracks Added to timelines
* SetActiveTrack
* TimelineControlTrack