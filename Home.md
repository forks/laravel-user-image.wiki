Welcome to the laravel-user-image wiki!

#Improvements:


## 1
// avoid stretch - change crop to fit
$filename = Auth::user()->name . time() . "." . $avatar->getClientOriginalExtension();
Image::make($avatar)->fit(300,300)
->save(public_path("/uploads/avatars/" . $filename ));

// delete users old image add this before uplading the new image. Remember to add "use File; on the top of the controller"
         if (Auth::user()->Avatarpath != "default.jpg") {
             $path = '/uploads/avatars/';
             $lastpath= Auth::user()->Avatarpath;
             File::Delete(public_path( $path . $lastpath) );

         }

#2
 // Delete current image before uploading new image 
if ($user->avatar !== 'avatar.png') { 
  $file = public_path('uploads/avatars/' . $user->avatar); 
  if (File::exists($file)) { 
      unlink($file); 
   } 
} 



