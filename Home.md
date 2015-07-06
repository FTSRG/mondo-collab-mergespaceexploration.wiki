# Welcome to the DSE Merge wiki!

DSE Merge is a design-space exploration based merge algorithm that use operations and constraints to find applicable solutions that can be used as the result of the merge. The operations and constraints can easily extended by other domain-specific ones.

## Design space exploration
Rule-based design space exploration (DSE) aims at finding optimal solutions from the several design candidates which satisfy several structural and numeric constraints, and they are reachable from an initial model by applying a sequence of exploration rules. The input of a rule-based DSE includes (1)
the initial model used as the start of the exploration, (2) goals and constraints which need to be satisfied by solutions (3) the set of exploration rules and (4) further guidance for the exploration process.

## Overview of the approach
The architecture of our approach, which exploits design space exploration for model merge, is depicted below.

![Overview of the architecture](https://raw.githubusercontent.com/wiki/FTSRG/mondo-collab-mergespaceexploration/figures/input-output_arch.png)

In order to define three-way model merge as a DSE problem 

1. the initial model comprises of the original model and the difference models between local and original models ∆L as well as the remote and original models ∆R;

2. the main goal is that there are no executable changes left in ∆L and ∆R along a specific exploration path, which can be further refined by domain-specific constraints;

3. the operations are defined in accordance with create, delete, set, add, remove objects or values (and potentially domain-specific operators);

The output of the merge process derived by DSE is a set of solutions where each solution consists of (i) the merged model Original' derived by applying a (non-extensible and non-conflicting) subset of (local and remote) changes on the original model; (ii) the set of non-executed changes ∆L',∆R'; and (iii) the collection of the deleted objects stored in Cemetery. Each solution is derived along an exploration trajectory from the initial state to solution state.

## How to use DSE Merge

DSE Merge defines an extension point: org.eclipse.viatra.dse.merge.configuration. Users should connect to the DSE Merge via this point. It requires two property: 

1. URI of the metamodel (EMF) that will be used in the merge process;
2. An implementation of DSEMergeConfiguration interface. It contains the description of the defined operations and constraints.

After that, DSE Merge can be initiated with the following method calls:

```
DSEMergeManager manager = DSEMergeManager.create(original, changeOL, changeOR);
Collection<Solution> solutions = manager.start();
```
## User interface

#### Description

The following figures show the basic parts of the user interface defined for DSE Merge.

1. Shows the original model
1. Shows the differences between the original and the local models (∆L)
1. Shows the differences between the original and the remote models (∆R)
1. Each difference has check box to mark it as '''must'''
1. The '''Calculate Solutions''' button is responsible for executing the DSE Merge engine
  ![User Interface - part 1](https://raw.githubusercontent.com/wiki/FTSRG/mondo-collab-mergespaceexploration/figures/editor_1.png)
1. The solution tab shows the calculated solutions. Each solution contains the deleted objects (elements under the '''Cemetery''') and unexecuted operations
1. Right click on a solution opens the context menu which has a '''Select solution #''' entry. Clicking on this entry will apply the solution onto the model
1. The '''Revert solution''' button is responsible for undoing the previous application of a solution
1. After applying a solution, the editor becomes dirty which means, that it can be saved (Ctrl + S by default) 
   ![User Interface - part 2](https://raw.githubusercontent.com/wiki/FTSRG/mondo-collab-mergespaceexploration/figures/editor_2.png)

#### How to use it with specific extensions

Currently, this is a little bit complicated part of the UI. First, you have to register a content type via '''org.eclipse.core.contenttype.contentTypes''' extension point for your extension.

```
   <extension
         point="org.eclipse.core.contenttype.contentTypes">
      <content-type
            base-type="org.eclipse.emf.ecore.xmi"
            file-extensions="your extension"
            id="Unique id of your content"
            name="Name of your content type"
            priority="high">
      </content-type>
   </extension>
```

After that, you have to register two part of DSE Merge UI with your previously created content type:

```
   <extension
         point="org.eclipse.compare.structureMergeViewers">
      <contentTypeBinding
            contentTypeId="Unique id of your content"
            structureMergeViewerId="org.eclipse.viatra.dse.merge.ui.structureMergeViewer">
      </contentTypeBinding>
   </extension>
```

```
   <extension
         point="org.eclipse.compare.contentMergeViewers">
      contentTypeBinding
            contentMergeViewerId="org.eclipse.viatra.dse.merge.ui.contentMergeViewer"
            contentTypeId="Unique id of your content">
      </contentTypeBinding>
   </extension>
```

Last, open the '''plugin.xml''' file inside the '''org.eclipse.viatra.dse.merge.ui'''. Search for the following line 29. and add your extension to that line:

```
   extensions="NODE_TYPE__EMF_EOBJECT,NODE_TYPE__EMF_RESOURCE,NODE_TYPE__EMF_RESOURCESET,your extension"
```

# Requirements

* EMF-IncQuery (>= 1.0.0) 
   - update site: https://hudson.eclipse.org/incquery/job/incquery-master/lastSuccessfulBuild/artifact/update-site/
* EMFCompare 
   - download page: https://www.eclipse.org/emf/compare/download.html
* Viatra-DSE 
   - git command: ```git clone git://git.eclipse.org/gitroot/viatra/org.eclipse.viatra```
   - wiki site to install: http://wiki.eclipse.org/VIATRA/DSE/UserGuide/Installation 

## Structure of the repository

#### Core plug-in (org.eclipse.viatra.dse.merge)

This package is responsible for the main functionality. Note: to eliminate the compile errors, (1) open model/merge.genmodel, (2) than generate the model code from it, (3) open model/scope.genmodel, (4) generate the model code from it

#### EMF Compare translator (org.eclipse.viatra.dse.merge.emf.compare)

DSE Merge uses its own comparison model that defines the differences between the merging models. This component is responsible for translating the output of EMF Compare to a comparison model that DSE Merge can use. In the future, we plan to implement several translators for other comparison technologies.

#### Edit plug-in (org.eclipse.viatra.dse.merge.edit)

This package is basically used by the graphical user interface of the merge. It contains some customized adapter factory for the comparison model of DSE Merge.

#### UI plug-in (org.eclipse.viatra.dse.merge.ui)

This plug-in integrates the DSE Merge to the Team Support API of Eclipse. It defines structured and content merge viewers. This plug-in makes it possible to use the DSE Merge for resolving conflicts under any kind of version control system.