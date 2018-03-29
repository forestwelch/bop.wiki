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
                        genre: '',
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
                        bio: '',
                        genre: ''
                        album_ids: [],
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
            songBar: {
                  currentTrack: '',
                  nextTrack: '',
                  prevTrack: '',
                  currentlyPlaying: '', // true/false
                  trackProgress: '', // some int between 0 and 1 for how far you are in the song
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
