Sample State

{
  entities:{

    users:{
      1: {
        id: 1,
        username: "adamlong1066",
        photo_url: flickr.com/1232
      },
      2: {
        id: 2,
        username: "bobvilla26",
        photo_url: flickr.com/3729
      },

    }

    projects:{
      42: {
        project_id: 42
        user_id: 1
        title: A-frame bookshelf
        body: Weld together the frame using half pieces of the square tubing to make shelf brackets.  Then screw on live-edge shelves
      }
      43: {
        project_id: 43
        user_id: 1
        title: edison bulb wood-block lamps
        body: Hollow out wood blocks then install electrical components.
      }
    }

    photos:{
      1:{
        photo_id: 1
        photo_url: 'https://www.facebook.com/photo.php?fbid=10104657280659405&set=pb.38421067.-2207520000.1536197578.&type=3&theater'
        user_id: 1
        project_id: 42
      }
      2:{
        photo_id: 2
        photo_url: 'faker_gem.photo_url'
        user_id: 1
        project_id: 43
      }
    }

    videos: {
      1: {
        video_id: 1
        video_url: 'faker_gem.video_url'
        user_id: 1
      }
      2: {
        video_id: 2
        video_url: 'faker_gem.video_url'
        user_id: 2
      }
    }

    comments: {
      1:{
        comment_id: 2
        project_id:1
        comment_title: "This looks stupid"
        comment_body: "Why did you make this?"
      }
      1:{
        comment_id: 3
        project_id:1
        comment_title: "The Moon Landing was fake!!!"
        comment_body: "Check out my SoundCloud"
      }
    }

    category: {
      category_id: 4
      category_title: "In the Shop"
      category_photo_url: 'faker_gem.photo_url'r
    }
  }
 errors:{
  
 }

 session:{
     id: null
}
}