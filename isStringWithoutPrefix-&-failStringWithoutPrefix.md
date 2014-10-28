[StringWithoutPrefixTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/strings/StringWithoutPrefixTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testStringNullWithNullPrefixFail() {
		String referenceA = null;
		String referenceB = null;
		try
		{
			if(checker.isStringWithoutPrefix(this, referenceA, referenceB))
			{
				failer.failStringWithoutPrefix(this, "referenceA", "referenceB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testStringEmptyWithNullPrefixFail() {
		String referenceA = "";
		String referenceB = null;
		try
		{
			if(checker.isStringWithoutPrefix(this, referenceA, referenceB))
			{
				failer.failStringWithoutPrefix(this, "referenceA", "referenceB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testStringNonEmptyWithNullPrefixFail() {
		String referenceA = "okay";
		String referenceB = null;
		try
		{
			if(checker.isStringWithoutPrefix(this, referenceA, referenceB))
			{
				failer.failStringWithoutPrefix(this, "referenceA", "referenceB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	
	@Test(expected=FailFastException.class)
	public void testStringNullWithEmptyPrefixFail() {
		String referenceA = null;
		String referenceB = "";
		try
		{
			if(checker.isStringWithoutPrefix(this, referenceA, referenceB))
			{
				failer.failStringWithoutPrefix(this, "referenceA", "referenceB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test
	public void testStringEmptyWithEmptyPrefixNoFail() {
		String referenceA = "";
		String referenceB = "";
		{
			if(checker.isStringWithoutPrefix(this, referenceA, referenceB))
			{
				failer.failStringWithoutPrefix(this, "referenceA", "referenceB");
			}
		}
		assertTrue("Expected referenceA & referenceB to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringNonEmptyWithEmptyPrefixFail() {
		String referenceA = "okay";
		String referenceB = "";
		{
			if(checker.isStringWithoutPrefix(this, referenceA, referenceB))
			{
				failer.failStringWithoutPrefix(this, "referenceA", "referenceB");
			}
		}
		assertTrue("Expected referenceA & referenceB to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testStringNonEmptyWithNonMatchingPrefixFailMessage() {
		String referenceA = "okay";
		String referenceB = "xyz";
		try
		{
			if(checker.isStringWithoutPrefix(this, referenceA, referenceB))
			{
				failer.failStringWithoutPrefix(this, "referenceA", "referenceB", "addition info");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test
	public void testStringNonEmptyWithMatchingPrefixNoFail() {
		String referenceA = "okay";
		String referenceB = "o";
		{
			if(checker.isStringWithoutPrefix(this, referenceA, referenceB))
			{
				failer.failStringWithoutPrefix(this, "referenceA", "referenceB");
			}
		}
		assertTrue("Expected referenceA & referenceB to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringNonEmptyWithMatchingPrefix2NoFail() {
		String referenceA = "okay";
		String referenceB = "ok";
		{
			if(checker.isStringWithoutPrefix(this, referenceA, referenceB))
			{
				failer.failStringWithoutPrefix(this, "referenceA", "referenceB", "additional info");
			}
		}
		assertTrue("Expected referenceA & referenceB to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringNonEmptyWithSelfPrefixNoFail() {
		String referenceA = "okay";
		String referenceB = referenceA;
		{
			if(checker.isStringWithoutPrefix(this, referenceA, referenceB))
			{
				failer.failStringWithoutPrefix(this, "referenceA", "referenceB", "additional info");
			}
		}
		assertTrue("Expected referenceA & referenceB to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
