# Direct to S3 Uploads

For many use cases, it is unnecessary to proxy file uploads through the application layer.  Certain cloud storage platforms, such as Amazon S3, allow for browsers to upload files directly to S3 to take the load off and bandwidth off of your application layer.

![image](https://cloud.githubusercontent.com/assets/2391584/19984538/1eb1ef30-a1cc-11e6-99d2-7245341e4b3d.png)


This has many advantages, including:
  * Bandwidth and load taken away from your application layer.
  * Your file streaming behavior is not as efficient as Amazon S3's.
  * Clients can upload arbitrarily large files (though you retain control!)

### Basic File Uploading
When a client wishes to begin an upload, have them choose a file.  It is desirable to know the file's name and content-type from the start.  After a file is chosen, submit a POST 

```elixir
form = Arc.Storage.S3.html_upload_form() #=> %{action: String.t, meta: Map.t, fields: Map.t}
```

This form has many options, which you can view here: (TODO)

To submit via Elixir:

```elixir
image_path = "/var/tmp/image.png"

multipart_fields =
  form.fields
  |> Map.to_list()
  |> Kernel.++([{:file, image_path}])

{:ok, response} = HTTPoison.post(form.action, {:multipart, multipart_fields})
```

To submit via Phoenix Forms:
```eex
    <% form = Arc.Storage.S3.html_upload_form() %>

    <%= form_tag(form.action, method: :post, multipart: true, csrf_token: false, enforce_utf8: false) do %>
      <%= for {name, value} <- form.fields do %>
        <%= tag(:input, type: "hidden", name: name, value: value) %>
      <% end %>

      <%= tag(:input, type: "file", name: "file") %>
      <br/>
      <%= submit("Submit") %>
    <% end %>
```