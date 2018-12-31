The linker takes a group of [Sin Object Files](SinObjectFile) and creates a single executable from them in [SIN Executable (.sml) Format](SML-Format). Its job is to resolve all references, assign memory addresses to symbols where necessary, and modify the program to update all address references. Until link time, memory locations for all labels and all variables using the `rs` or `db` assembler directives are unknown; at link time, these locations are determined and the program file is written accordingly.

# Using the Linker

## Overview

## Class Members

## Algorithms
