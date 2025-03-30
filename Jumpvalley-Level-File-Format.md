This document describes the Jumpvalley Level File Format (to be implemented).

## Motivation

Godot's TSCN/SCN files are great for packing Jumpvalley levels into a file. However, TSCN/SCN files can point to scripts, and they get executed when calling the `Scene.Instantiate()` method in the Godot API. Adversaries can easily leverage this to run malicious code behind the user's back.

One way that such an attack can be prevented is to use a custom file format for storing levels. When reading a file of this format, caution must be taken to not execute any code that could be included in these files.

## Info

File extension: `.jvlvl`

## Structure of the file format

TO-DO
