# Interview Lab · Spring Boot

Practice HTTP APIs with Spring Boot MVC. The starter test uses MockMvc and the application context. No database or external service is required.

## Start

Use JDK 21 or later with `JAVA_HOME` set. The project targets Java 21. The bundled Maven Wrapper downloads Maven and dependencies on first use.

```powershell
.\mvnw.cmd spring-boot:run
```

Open [GET /health](http://localhost:8080/health) and expect `ready`. For macOS or Linux, substitute `./mvnw` for `.\mvnw.cmd` throughout.

## Verify

```powershell
.\mvnw.cmd test
.\mvnw.cmd clean verify
```

Start with [the smoke test](src/test/java/dev/interviewlab/StatusControllerTest.java). Replace the readiness check when the task changes the behavior it covers.

## Start a task

Check `git status --short`. With a clean working tree, run `git switch -c task/my-exercise main` using a unique name. Keep `main` as the starter and keep each attempt on its own branch.

Add the prompt, success criteria and later the review to this README on the task branch. Preserve the setup commands. Keep confidential prompts and personal feedback local.
