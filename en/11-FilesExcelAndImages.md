# File Upload, Excel and Images

- [Example: Uploading an Image](#example-uploading-an-image)
- [Resizing an Image](#resizing-an-image)
- [Exporting to Excel](#exporting-to-excel)
- [Reading CSV](#reading-csv)
- [File Operations](#file-operations)

## Example: Uploading an Image <a name="example-uploading-an-image"></a>

```shell
Projects/Frontend/Views/Gallery/main.wizard.php
```

```html
<p>{{ $message }}</p>

@Form::enctype('multipart')->csrf()->open('gallery')
    @Form::file('photo')
    @Form::submit('send', 'Upload')
@Form::close()
```

```shell
Projects/Frontend/Controllers/Gallery.php
```

```php
<?php namespace Project\Controllers;

use Post, Upload, View, Security;

class Gallery extends Controller
{
    public function main()
    {
        $message = NULL;

        if( Post::send() && Security::validCSRFTokenKey() )
        {
            Upload::extensions('jpg', 'jpeg', 'png')
                  ->mimes('image/jpeg', 'image/png')
                  ->maxsize('2MB')
                  ->convertName()
                  ->start('photo');

            $message = Upload::error() ?: 'Uploaded: ' . Upload::info()->encodeName;
        }

        View::message($message);
    }
}
```

Files are saved in the `Projects/Frontend/Resources/Uploads/` directory. `convertName()` cleans special characters and spaces from the file name. Save the `Upload::info()->encodeName` value in the database.

> **Warning**
> Do not trust only the extension. `mimes()` also checks the real type of the file.

## Resizing an Image <a name="resizing-an-image"></a>

```php
$small = Thumb::path(UPLOADS_DIR . 'photo.jpg')->resize(300, 200)->create();

echo Html::image($small);
```

The small copy is created once and reused in later calls. The original image does not change.

## Exporting to Excel <a name="exporting-to-excel"></a>

```shell
Projects/Frontend/Controllers/Export.php
```

```php
<?php namespace Project\Controllers;

use DB, Excel;

class Export extends Controller
{
    public function main()
    {
        $rows = [['Product', 'Price']];

        foreach( DB::get('products')->result() as $product )
        {
            $rows[] = [$product->name, $product->price];
        }

        Excel::arrayToCSV($rows, 'products', true);

        exit;
    }
}
```

Excel opens this file directly. The third parameter, `true`, makes non-English characters display correctly in Excel. Without `exit`, the HTML of the page is also added to the file.

## Reading CSV <a name="reading-csv"></a>

```php
$rows = Excel::CSVToArray('list.csv');                     # delimiter ;
$rows = Excel::delimiter(',')->CSVToArray('list.csv');     # delimiter ,
```

## File Operations <a name="file-operations"></a>

```php
File::write(FILES_DIR . 'note.txt', 'Hello');     # writes
File::append(FILES_DIR . 'note.txt', ' World');   # appends
File::read(FILES_DIR . 'note.txt');               # reads
File::delete(FILES_DIR . 'note.txt');             # deletes
Folder::files(FILES_DIR);                         # files in the directory
```

More details (in Turkish): [Upload](https://docs.znframework.com/filesystem/yukleme-kutuphanesi), [Excel](https://docs.znframework.com/filesystem/excel-kutuphanesi), [Image Processing](https://docs.znframework.com/image-processing-libraries/resim-isleme-kutuphanesi)
