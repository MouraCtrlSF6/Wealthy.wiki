## Summary

Wealthy is a personal finance plataform, currently **in-development** built with .NET. It provides account registration, email confirmation, and sign-in, and lays the groundwork for organizing income and expenses.

#### 💡 Why Wealthy it exists

Wealthy aims to help people understand where their money goes by organizing income and expenses into categories. The API is in development, with the account flow in place and transaction management still to come.

#### 💰 What it offers

- Account registration through Amazon Cognito, with a corresponding user record saved in PostgreSQL.
- Email confirmation using a code from Cognito. The API also updates the confirmation status in PostgreSQL.
- Sign-in with an email address and password. Cognito issues the session tokens.
- A category endpoint that returns the submitted category with a generated ID. Database persistence is pending.
- Interactive API documentation through Swagger UI in the development environment.
  To try the account flow in Swagger UI, register a test account, enter the confirmation code sent to your email, and sign in. Registration creates an account in the configured Cognito user pool.

#### 🛠️ Technologies

The API runs on .NET 10 and ASP.NET Core. MediatR 14.2.0 dispatches requests to use-case handlers. EF Core 10.0.14 and the Npgsql provider 10.0.3 connect the API to PostgreSQL. Amazon Cognito, accessed through the AWS SDK 4.0.106.6, handles account registration, confirmation, and sign-in. ASP.NET Core OpenAPI 10.0.13 and Swagger UI 10.3.1 provide API documentation.

