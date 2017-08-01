This is an example which demonstrates how a rule from KAMP4BP is written in KAMP-DSL.

## Project
Please checkout the KAMP-DSL-Installer and navigate into the [Example](https://github.com/MartinLoeper/KAMP-DSL-Installer/tree/master/Example) directory.
Import both projects using <kbd>Import -> Existing Projects into Workspace</kbd>, select the *Example* directory and activate the checkbox 'Copy projects into workspace' -> Finish.

## Sample Rule
The sample rule represents the following lookup method: [ISArchitectureModelLookup#lookUpInterfacesAndSignaturesWithSignatures(ISArchitectureVersion, Collection<Signature>)](https://github.com/KAMP-Research/KAMP4IS/blob/master/edu.kit.ipd.sdq.kamp4is/src/edu/kit/ipd/sdq/kamp4is/core/ISArchitectureModelLookup.java#L199) which in turn is used by [BPChangePropagationAnalysis#calculateAndMarkToInterfacePropagation(BPArchitectureVersion)](https://github.com/MartinLoeper/KAMP4BP/blob/master/edu.kit.ipd.sdq.kamp4bp/src/edu/kit/ipd/sdq/kamp4bp/core/BPChangePropagationAnalysis.java#L315).

If you comment out the body of one of these methods you can compare the result of your custom dsl-expressed rule.
Please note, that the methods above do a bit more. In particular the method *calculateAndMarkToInterfacePropagation(BPArchitectureVersion)* takes into account EntryLevelSystem calls. This is not covered by our sample rule. The sample rule covers Interface changes (ISModifyInterface items) only.

> If you want to comment-out existing lookup or calculate methods in KAMP4BP, you have to start KAMP in debugging mode. Once you save changes, the JVM is hot swapping your code and you are ready to go without restarting KAMP.
Please note that you are limited to intra-method changes ([as explained here](https://stackoverflow.com/questions/34473125/why-is-javas-debugging-hot-swap-limited-to-intra-method-changes)).
```
// we refer to the palladio component model (version 5.2)
import "http://palladiosimulator.org/PalladioComponentModel/5.2" as pcm

// we need these imports if we write code that targets the kamp submodules bp+is
import-package edu.kit.ipd.sdq.kamp4bp.core
import-package edu.kit.ipd.sdq.kamp4is.core
import-package edu.kit.ipd.sdq.kamp4is.model.modificationmarks
import-package edu.kit.ipd.sdq.kamp4bp.model.modificationmarks 

// the rules which are converted to source code into the gen.rule folder
rule test: pcm::OperationSignature -> interface__OperationSignature;                        
	insert edu.kit.ipd.sdq.kamp4is.model.modificationmarks.ISModificationmarksFactory#createISModifyInterface 
        into edu.kit.ipd.sdq.kamp4is.model.modificationmarks.ISChangePropagationDueToDataDependencies#getInterfaceModifications;
```

The rule *test* represents a corner case in which you might choose between a ForwardLookup and a BackwardLookup.
In our example above we use a forward lookup, though a backward lookup would yield the same result.
If you want to know how to choose between forward and backward lookups and why we favor forward lookups if both types are applicable, please visit [issue #46](https://github.com/MartinLoeper/KAMP-DSL/issues/46).