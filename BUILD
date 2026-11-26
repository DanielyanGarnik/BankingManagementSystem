load("@rules_cc//cc:cc_binary.bzl", "cc_binary")

cc_binary(
    name = "banking_management_system",
    srcs = [
        "src/main.cpp",
        "src/Account.cpp",
        "src/Bank.cpp",
        "include/Account.h",
        "include/Bank.h",
    ],
    copts = ["-std=c++17"],
    includes = ["include"],
)
