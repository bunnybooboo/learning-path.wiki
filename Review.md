def write_review_file( files, dir )
  review_filename = "Review.md"
  contents = "## Review Images\n\n"
  files.each do |f|
    contents += "### #{f} \n[[#{dir}/#{f}]]\n\n"
  end

  File.write review_filename, contents
  oid = @repo.write( contents, :blob )
  @index.add(:path => review_filename, :oid => oid, :mode => 0100644)
end
