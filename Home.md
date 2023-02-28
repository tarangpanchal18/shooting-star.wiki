- composer.json
  - "spatie/image": "^2.2"

- controller
```
public function upload(Request $request)
{
    $image = $request->file('file');
    $ext = $image->extension();
    $imageName = "PRO_" . "1_" . time() . '_'. rand(0,1000) . '.' . $ext;
    $path = public_path('images/1/original');
    $image->move($path, $imageName);

    $imageUpload = new ProductImage();
    $imageUpload->product_id = 1;
    $imageUpload->filename = $imageName;
    $imageUpload->save();

    return response()->json([
        'success'=>$imageName
    ]);
}

public function removeUpload(Request $request)
{
    $imageUpload = new ProductImage();
    $data = $imageUpload->where('filename', $request->file_name);
    $data->delete();

    $path = public_path('images/1/original/');
    unlink($path . $request->file_name);

    return response()->json([
        'success' => $request->file_name
    ]);
}
```

- Model
```
public function images() {
  return $this->hasMany(ProductImage::class);
}

public function product() {
  return $this->belongsTo(Product::class);
}
```

- Migration
```
$table->id();
$table->foreignId('product_id')->constrained();
$table->text('filename');
$table->text('filename_md')->nullable();
$table->text('filename_sm')->nullable();
$table->enum('status', ['Active', 'InActive'])->default('Active');
$table->timestamps();
```

- View
```
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/dropzone/5.4.0/min/dropzone.min.css">
<script src="//ajax.googleapis.com/ajax/libs/jquery/1.9.1/jquery.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/dropzone/5.4.0/dropzone.js"></script>

@if($data['action'] != 'Add')
<hr>
<form method="post" enctype="multipart/form-data" class="dropzone" id="productImgUpload">
    @csrf
</form>
<button style="margin-top:5px;" type="submit" id="processDropZone" class="btn btn-sm btn-primary">Submit</button>
@endif

<script type="text/javascript">
    Dropzone.options.productImgUpload = {
        autoProcessQueue: false,
        maxFilesize: 10,
        maxFiles: 10,
        parallelUploads: 10,
        uploadMultiple: false,
        addRemoveLinks: true,
        dictMaxFilesExceeded: "You can only upload upto 5 images",
        dictRemoveFile: "Delete",
        dictCancelUploadConfirmation: "Are you sure to cancel upload?",
        dictRemoveFileConfirmation:  "Are you sure?",
        acceptedFiles: ".jpeg,.jpg,.png,.gif",
        url: '{{ route('product.upload') }}',
        init: function () {

            var myDropzone = this;

            this.on('sending', function(file, xhr, formData) {
                var data = $('#productImgUpload').serializeArray();
                $.each(data, function(key, el) {
                    formData.append(el.name, el.value);
                });
            });

            this.on("removedfile", function(file) {
                $.post('{{ route('product.removeUpload') }}', {
                    "_token": "{{ csrf_token() }}",
                    file_name: file.name
                });
            });

            @forelse($data['product']->images as $val)
                var mockFile = {
                    name: '{{ $val['filename'] }}',
                };
                myDropzone.options.addedfile.call(myDropzone, mockFile);
                myDropzone.options.thumbnail.call(myDropzone, mockFile, "{{ asset('images/1/original/' . $val['filename']) }}");
            @empty
            @endforelse

            $("#processDropZone").click(function (e) {
                e.preventDefault();
                myDropzone.processQueue();
            });
        }
    }
</script>
```

- Web.php
```
Route::post('doupload', [ProductController::class, 'upload'])->name('product.upload');
Route::post('doremove', [ProductController::class, 'removeUpload'])->name('product.removeUpload');
```