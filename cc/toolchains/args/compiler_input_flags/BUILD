load("//cc/toolchains:feature.bzl", "cc_feature")
load("//cc/toolchains/impl:args_for_compiler.bzl", "cc_args_for_compiler")

cc_feature(
    name = "feature",
    args = [
        ":flags",
        ":flags_windows",
        ":header_parsing_args",
    ],
    overrides = "//cc/toolchains/features/legacy:compiler_input_flags",
    visibility = ["//visibility:public"],
)

cc_args_for_compiler(
    name = "flags",
    actions = [
        "//cc/toolchains/actions:compile_actions_without_header_parsing",
        "//cc/toolchains/actions:cpp20_module_actions",
    ],
    args = [
        "-c",
        "{source_file}",
    ],
    exclude_compilers = [
        "msvc-cl",
        "clang-cl",
    ],
    format = {"source_file": "//cc/toolchains/variables:source_file"},
    requires_not_none = "//cc/toolchains/variables:source_file",
)

cc_args_for_compiler(
    name = "flags_windows",
    actions = [
        "//cc/toolchains/actions:compile_actions_without_header_parsing",
        "//cc/toolchains/actions:cpp20_module_actions",
    ],
    args = [
        "/c",
        "{source_file}",
    ],
    compilers = [
        "msvc-cl",
        "clang-cl",
    ],
    format = {"source_file": "//cc/toolchains/variables:source_file"},
    requires_not_none = "//cc/toolchains/variables:source_file",
)

cc_args(
    name = "header_parsing_args",
    actions = ["//cc/toolchains/actions:cpp_header_parsing"],
    args = ["{source_file}"],
    format = {"source_file": "//cc/toolchains/variables:source_file"},
    requires_not_none = "//cc/toolchains/variables:source_file",
)
