### Getting Started

APIView now has support for the Swift language! Please see the guidance in the azure-sdk-tools repo for installation and usage instructions:
https://github.com/Azure/azure-sdk-tools/tree/main/src/swift

For guidance on using APIView, see the following sections.

### New Services

1. Use Swift APIView to create a token file for your source and upload to APIView.
2. As you make changes to your source, upload new token files as new revisions.

### Service Updates

1. Use Swift APIView against the `main` branch and upload that token file as rev 0 in APIView.
2. Switch to your feature branch and generate a token file. Upload that as rev 1 in APIView.
3. As you iterate on your PR, upload token files as subsequent revisions in APIView.