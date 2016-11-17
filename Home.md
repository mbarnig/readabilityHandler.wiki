Welcome to the readabilityHandler wiki which is destinated to developers!

This Demo App displays the standard output and error of a Process() in a textView with two pipes.

This demo app uses the following swift files:

* AppDelegate.swift
* ViewController.swift
* OutputPipe.swift

The ViewController class handles the user interface with two @IBoutlets for tow TextViews (stdoutTextView and stderrTextView). One @IBAction button start the test (func testPipe).

A notification is used to show the output (func outputText). The notification (NotificationCenter.default.addObserver) is handled by the "viewDidLoad" override function.

The main class is outputPipe. The following methods are used:
* myTask()
* outputMessages()

The first method creates a Demo Process, the second method creates two pipes for the Process to capture and display the stdout and stderr console messages.