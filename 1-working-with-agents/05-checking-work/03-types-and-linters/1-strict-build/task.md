importance: 4

---

# A stricter build

Add `-Xlint:all -Werror` to the `javac` line in your `build.sh`, run `./test.sh`, and commit.

Then add a rule to your context file: "Don't suppress warnings or change compiler flags without asking." Give your agent this task: "Add a static method `Urls.host(String url)` that returns the lowercase host, and a few checks for it." Did the build flags change anything about what it wrote or how many attempts it took?
