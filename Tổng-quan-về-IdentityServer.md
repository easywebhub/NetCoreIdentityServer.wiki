
##Tham khảo:

http://docs.identityserver.io/en/release/

##Phân biệt IdentityServer3 vs IdentityServer4

Identity Server is designed to run as a self-hosted component, which was difficult to achieve with ASP.NET 4.x with MVC still being tightly coupled to IIS, and System.Web, resulting in an internal view engine served up by the katana component. With Identity Server 4 running on ASP.NET Core, we can now use any UI technology and host IdentityServer in any environment ASP.NET Core can run in. This also means we can now integrate with existing login forms/systems, allowing for in place upgrades.

(Tham khảo https://www.scottbrady91.com/Identity-Server/Getting-Started-with-IdentityServer-4)

Về cơ bản thì IdentityServer3 và 4 không có khác biệt nhiều về concepts. Tuy nhiên IdentityServer3 thì được build trên nền tảng Katana ( không còn dc phát triển bởi Microsoft), còn IdentityServer4 được build trên .Net Core có thể triển khai trên x-platform. Vậy nên IdentityServer4 là option tốt hơn cả.

##Client

##Scopes

Scopes: Models an OpenID Connect (Identity scopes like email, given_name etc.) or OAuth2 (Resouece scopes like your WebApi that you want to protect it's data) scopes.