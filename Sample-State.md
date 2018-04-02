# Sample State
```
{
      entities: {
            users: {
                  1: {
                        id: 1,
                        username: 'nwelchr',
                        playlistIds: [1, 2],
                        song_ids: [1, 2, 3, 4, 5], // library
                        profileImgUrl: '/profile.jpg',
                  },
            },

            songs: {
                  1: {
                        id: 1,
                        title: 'Nick Welch',
                        genre_id: [],
                        mp3Url: '...'
                        artistId: 5,
                        featuredArtistId: 3,
                        playlistIds: [1, 2],
                        ord: 5,
                        numOfPlays: 426
                  },
            },

            playlists: {
                  1: {
                        id: 1,
                        title: '',
                        songIds: [1, 2],
                        followingUsers: [1, 2, 3],
                  }
            },

            artists: {
                  1: {
                        id: 1,
                        name: '',
                        about: '',
                        genre_id: [],
                        album_ids: [],
                        imageUrl: '',
                  }
            },
            albums: {
                  1: {
                        id: 1,
                        name: '',
                        imageUrl: '',
                  }
            }

      },

      ui: {
            playBar: {
                  currentTrack: '',
                  nextTrack: '',
                  prevTrack: '',
                  currentlyPlaying: '', // true/false
                  trackProgress: '', // (0..1)
                  volume: '',
                  replayStatus: '', // noReplay, replayPlaylist, replaySong
                  shuffle: '', // true, false
            },
      },

      errors: {
            session: ['Incorrect username or password.'],
            addSong: ['This song has already been added.']
            createPlaylist: ['Playlist name cannot be blank.']
            deletePlaylist: ['You are not allowed to delete this playlist.']
      },

      session: {
            currentUser: {
                  email: 'demouser@demo.com',
                  name: 'Demo User'
            }
      }
}
```

Things to discuss:
- Would `genre` just be a constant somewhere containing strings of all the genres, and the `genre_id` would just index into that? Would we then have to make this `GENRES` constant global? *OR* would we not have a `genre_id` and just have a `genre` as a string (for `users`, )
- `trackProgress` value between 0 and 1, with some sort of `parseTrackProgress()` instance method in my `PlayBarContainer`?