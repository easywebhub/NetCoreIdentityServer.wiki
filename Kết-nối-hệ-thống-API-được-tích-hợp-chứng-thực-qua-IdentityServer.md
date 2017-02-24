##Tham khảo

http://docs.identityserver.io

##Config server API 
    
      app.UseIdentityServerAuthentication(new IdentityServerAuthenticationOptions
            {
                Authority = "http://id.easyadmincp.com",
                RequireHttpsMetadata = false,

                ApiName = "apis_fullaccess", // token trả về phải có aud chứa Resource này ( ApiName) thì mới xác thực, Không qui định thì là ALL, ko ràng buộc
                AllowedScopes = { "apis_fullaccess__read", "apis_fullaccess__write" } // client phải request token với 1 trong các scope này mới dc chứng thực, KHONG QUI DINH -> ALL, ko ràng buộc

            });

