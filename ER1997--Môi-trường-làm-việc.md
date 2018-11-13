
# Error figbug môi trường làm việc hay code

### 1) Ngrok
**Vấn đề**:  Khi ánh xạ port thì lỗi **bag gateway** Với project web api .

**Nguyên nhân** :do cấu hình host trong lớp program.cs chưa đúng .

**Cách sửa** :Vào file Program.cs thêm đoạn code sau :

```
 public static IWebHostBuilder CreateWebHostBuilder(string[] args) =>
            WebHost.CreateDefaultBuilder(args).UseKestrel(options => {
                    
                    options.Listen(IPAddress.Any, 5002);
                })

                .UseStartup<Startup>();
    }

```    

    
    
