# The-Bard

## Goal of The Bard
The purpose of the project is to create a website using HTML, CSS, Javascript, and DOM API that will allow its users to discover music artists, learn about them, and favorite them.

## Functionalities
The functionalities of The Bard include:
- Filtering on the explore page, filters include:
  - Alphabetical (A-Z) & reverse alphabetical (Z-A)
  - Genre
  - Roles
  - Types
- Searching for Artists or Bands using the search bar on the explore page
- Favorite and unfavorite artists

## Technologies used
- Visual Studio Code
- Flask API
- Jinja2
- Werkzeug

## Languages used
- Python
- HTML
- CSS
- JavaScript

## Architecture & Design
- Goal:
  - Help users discover music artists they might like
- What is out of scope:
  - Recommending artists
  - Showing which artists are trending currently
  - Linking artist profiles from Youtube, Spotify, iTunes, etc.
- External actors & systems:
  - Users:
    - People who want to find a new artist to listen to
    - People who want to change up the music they listen to
  - Third-Party APIs:
    - MusicBrainz API
    - theAudioDb API
    - Flask API
  - Key constraints & quality goals
    - theAudioDb API & MusicBrainz API sometimes causes the user to have to reload the page to see artists displayed on the page, we aim to find a way to fix this issue
- Major building blocks:
  - Front-end files include:
    - explore.html
    - fav.html
    - home.html
  - Back-end files include:
    - back.py
- Architectural style:
  - Buttons, UI, are all created and displayed through the front-end files
  - Functionality of buttons such as filtering, searching, deciding how many artists are displayed on each page for the explore tab are all done in the back end
  - Favorited artists are all stored locally
- Data Flow:
  - User filters on explore page, this builds a MusicBrainz Lucene query from whitelisted filters in the back end
  - User searches for an artist on the explore page which also builds a MusicBrainz Lucene query from whitelisted filters in the back end
  - When users look at artists on the explore page, there is a limit how many artists are displayed per page. This limit is set in the backend.
 - Key Decisions, Trade-offs & Risks
   - MusicBrainz API was used so that we could access every artist name and information possible without having to hard code it ourselves. The trade-off with this is that the artist information is limited to only their place of origin, name, and what kind of artist they are, it is not as detailed as biographies seen in a Spotify artist's bio.
   - theAudioDb API was used to access and link every artist's image to their name without having to look for images and add them ourselves. The trade-off with this is that the API gets busy sometimes which causes the user to have to refresh the page to see the artists that are displayed.
   - Sorting is partial:
     - For A to Z and Z to A filtering, the code fetches the first 100 results and sorts those in Python. These sorted pages only cover the top 100 relevant matches, not all artists are covered
     - MusicBrainz API can't sort by name on the server side (this is an API limitation)
  - Image loading blocks page rendering
    - Each explore page makes up to twenty four calls to TheAudioDB (this is three at a time, five second timeout each) before returning any HTML
    - If an image is cold cached, this makes the page load slow, and a slow API makes them very slow
  - Image matching
    - Images are only matched to an artist by name only
    - `search.php?s=<name>` returns whichever artist TheAudioDB matches first
    - Artists with common duplicate names can get the wrong picture
  - Autocomplete over-fetches. `search_artists(query) uses default limit=PG_SIZE` (default page size is twenty four artists) but only `[:8]` is used
  - Shared rate-limit queue
    - Autocomplete and explore requests share the same one-per-second limiter. When a user types while the page loads, they can see delays sinve each call waits its turn
  - Unbounded in-memory caches
    - `_image_cache` and `_suggest_cache` have no size limit or expiry
    - Anyone can fill the search bar with arbitrary search terms
    - Checked data never refreshes
  - Default browse view is unstable
    - Without filters, the query is just musician types and siz genre tags
    - Without search term, MusicBranz relevance scores is mostly ties, so "featured" ordering may be random
  - Narrow exception handling
    - Only `RequestException` is caught around calls to MusicBrainz
    - if the response is valid JSON, but is missing "artists" or "count", then `data["artists"]` raises a `KeyError` and returns 500
## Documentation
- GitHub location of code:
   - Front-end files are located in the folder named `templates`.
     - The home page file (`home.html`) is where code for our homepage is stored. This page gives information on what the website is for, and what the goal of it is.
     - The explore page file (`explore.html`) is where code for our explore page is located. This page allows users to browse through all artists that the APIs we used have on their database. It's also the page where they can use the filter to look for something in particular. The search bar is also on this page, the user can use it to look for a specific artist by letter, or name.
     - The favorites page file (`fav.html`) is where code for our favorites page is located. This page displays all the artists that users have favorited. They can also unfavorite any artists on this page too.
  - Back-end:
    - Our back-end file (`back.py`) is where all code for our back-end is located. In this file, we interact with the APIs, set a limit to how many artists are displayed per page, etc.

- Deployment & Run instructions:
  1. Open your terminal and clone the repository
  2. Navigate to the project using `cd path/to/your/project`
  3. Install Python
     - If you are using a MacOS terminal use:
       - `brew install python`
     - If using Linux:
       - `sudo apt update
  sudo apt install python3 python3-pip`
     - If Windows:
       - `winget install Python.Python.3.14`
  5. Create your virtual environment
     - MacOS & Linux:
       - `python3 -m venv .venv`
    - Windows:
      - `python -m venv .venv` or `py -m venv .venv`
  6. Activate your virtual environment
    - MacOS & Linux:
      - `source .venv/bin/activate`
    - Windows (Command Prompt):
      - `.venv\Scripts\activate.bat`
    - Windows (PowerShell):
      - `.venv\Scripts\Activate.ps1`
  7. Install what is in the requirements.txt file
    -  `pip install -r requirements.txt`
  8. Run Flask API
    - `flask --app back run`
  9. Open up the website
    - After running flask, the terminal should give you a link at `http://127.0.0.1:5000`
      - If you are doing this through Visual Studio Code, there should be a notification that pops up in the bottom right corner of the text editor that asks if you want to open the website in your brower (click the blue button)
    - Copy and paste the link into your browser, the link should take you to the home page of the website

