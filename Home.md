A very short how-to for the very basic version 1.0

    File file = new File("C:\\path\\to\\my\\track");

    // Create iTunes wrapper instance
    ITunes iTunes = new ITunes();

    // Add a track and set some properties
    Track track = iTunes.addFile(file.getAbsolutePath());
    track.setPlayedCount(42);
    track.setPlayedDate(new Date(0));
    track.setRating(Rating.One);
    track.setSkippedCount(23);
    track.setSkippedDate(new Date(500000000000l));

    // Create playlist and add track set up above
    Playlist playlist = iTunes.createPlaylist("testPL");
    playlist.addFile(file.getAbsolutePath());