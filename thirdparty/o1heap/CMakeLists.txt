project("o1heap")

add_library(liberty_o1heap "o1heap.h" "o1heap.c")
target_include_directories(liberty_o1heap PUBLIC ".")