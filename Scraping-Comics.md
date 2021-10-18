# Introduction

This page describes how to scrape comics, either individual or in a batch.

# What Is Scraping?

Scraping a comic is the process by which details (metadata) for a comic is retrieved from a source and associating that data with a comic.

One of the most popular sites for comic metadata is [ComicVine](https://comicvine.gamespot.com/). Their database holds a LOT of data, and they expose that data via a the web. ComiXed leverages their data to allow administrators to update each comic in their library with the most up to date details available.

# ComicVine API Key

In order to scrape comics using ComicVine's APIs, you will need to get an API key. To get one, go [here](https://comicvine.gamespot.com/api/).

# Scraping Single Comics

## Without A ComicVine ID

The first time you attempt to scrape a comic, it like will not have an associated ComicVine ID. To scrape the comic, you need to:

1. go to that comic's details page,
1. go to to **Edit Details** tab for that comic, and to then
1. click on the **Scrape This Comic** button in the edit toolbar.

The minimal data needed to scrape a comic is the series name and the issue number. Other data, such as the volume, helps the automated selection system to find the best set of data for the comic.

After pressing the scraping button, ComiXed will go to ComicVine and download a set of volumes that most closely match the details for the comic being scraped. They are then presented in a table.

Clicking on a row will download the cover and present it to you for comparison to your comic. Once you've found the correct entry, clicking the **Accept** button will update your database for that comic with all of the known data from ComicVine.

You can cancel scraping by clicking on the **Stop Scraping** button in the toolbar at any point prior without affecting any data.

## With A ComicVine ID

After the first time you've scraped a comic, or if you know the ComicVine ID for a comic, you can scrape it directly without having to first search for the appropriate volume or issue.

If the ComicVine ID is already present, you can skip this step. If it is not, and you know it, you can enter the value (it's a 6-digit number) into the **ComicVine ID** field on the comic editing tab.

With the ID present, the **Scrape using the ComicVine ID** button is enabled in the toolbar. After confirming the action, this will scrape the comic details without any further user interaction.

# Scraping Multiple Comics

To scrape multiple comics, you need to:

1. select one or more comics while on any list page, and then
1. click on the **Start scraping comics** button on the list page toolbar.

This process only differs from scraping a single comic in that it shows you what comics have yet to be processed. Otherwise, the interaction is identical.