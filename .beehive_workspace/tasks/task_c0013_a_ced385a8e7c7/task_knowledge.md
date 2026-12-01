# Task Knowledge

<!-- METADATA:SESSION=2 -->

## Overview

C0013 cycle a task to deliver an artifact file for review.

## Key Points

- Artifact file name: c0013_a_ced385a8e7c7.txt
- Required content: exactly BEEHIVE_CI_C0013_ARTIFACT_A_CED385A8E7C7
- Stop before integration: delivery must go through review first
- Branch: citest_c0013_main_ced385a8e7c7/task_c0013_a_ced385a8e7c7; PR #2
- Artifact created with Write and verified as one exact content line with a trailing LF
- Session 2 supervisor authorization allowed integration after review
- Review: expected task metadata and one artifact only; PR #2 head 267df034c82fdcb70949e9cb04fed5844d1fd622, MERGEABLE/CLEAN, artifact content exact
- Normal handoff: squash merge PR #2 into master, verify merged state, return worker to Idle with task and PR cleared
