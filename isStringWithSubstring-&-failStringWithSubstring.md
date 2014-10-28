[StringWithSubstringTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/strings/StringWithSubstringTest.java):

	// 3rd - normal cases
	
	@Test
	public void testStringNullWithNullSubstringNoFail() {
		String referenceA = null;
		String referenceB = null;
		{
			if(checker.isStringWithSubstring(this, referenceA, referenceB))
			{
				failer.failStringWithSubstring(this, "referenceA", "referenceB");
			}
		}
		assertTrue("Expected referenceA & referenceB to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringEmptyWithNullSubstringNoFail() {
		String referenceA = "";
		String referenceB = null;
		{
			if(checker.isStringWithSubstring(this, referenceA, referenceB))
			{
				failer.failStringWithSubstring(this, "referenceA", "referenceB");
			}
		}
		assertTrue("Expected referenceA & referenceB to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringNonEmptyWithNullSubstringNoFail() {
		String referenceA = "okay";
		String referenceB = null;
		{
			if(checker.isStringWithSubstring(this, referenceA, referenceB))
			{
				failer.failStringWithSubstring(this, "referenceA", "referenceB");
			}
		}
		assertTrue("Expected referenceA & referenceB to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	
	@Test
	public void testStringNullWithEmptySubstringNoFail() {
		String referenceA = null;
		String referenceB = "";
		{
			if(checker.isStringWithSubstring(this, referenceA, referenceB))
			{
				failer.failStringWithSubstring(this, "referenceA", "referenceB");
			}
		}
		assertTrue("Expected referenceA & referenceB to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testStringEmptyWithEmptySubstringFail() {
		String referenceA = "";
		String referenceB = "";
		try
		{
			if(checker.isStringWithSubstring(this, referenceA, referenceB))
			{
				failer.failStringWithSubstring(this, "referenceA", "referenceB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testStringNonEmptyWithEmptySubstringFail() {
		String referenceA = "okay";
		String referenceB = "";
		try
		{
			if(checker.isStringWithSubstring(this, referenceA, referenceB))
			{
				failer.failStringWithSubstring(this, "referenceA", "referenceB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test
	public void testStringNonEmptyWithNonMatchingSubstringNoFail() {
		String referenceA = "okay";
		String referenceB = "xyz";
		{
			if(checker.isStringWithSubstring(this, referenceA, referenceB))
			{
				failer.failStringWithSubstring(this, "referenceA", "referenceB");
			}
		}
		assertTrue("Expected referenceA & referenceB to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testStringNonEmptyWithMatchingPrefixFail() {
		String referenceA = "okay";
		String referenceB = "ok";
		try
		{
			if(checker.isStringWithSubstring(this, referenceA, referenceB))
			{
				failer.failStringWithSubstring(this, "referenceA", "referenceB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testStringNonEmptyWithMatchingSubstringFailMessage() {
		String referenceA = "okay";
		String referenceB = "ka";
		try
		{
			if(checker.isStringWithSubstring(this, referenceA, referenceB))
			{
				failer.failStringWithSubstring(this, "referenceA", "referenceB", "additional info");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}

	@Test(expected=FailFastException.class)
	public void testStringNonEmptyWithMatchingPostfixFail() {
		String referenceA = "okay";
		String referenceB = "ay";
		try
		{
			if(checker.isStringWithSubstring(this, referenceA, referenceB))
			{
				failer.failStringWithSubstring(this, "referenceA", "referenceB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testStringNonEmptyWithSelfSubstringFailMessage() {
		String referenceA = "okay";
		String referenceB = referenceA;
		try
		{
			if(checker.isStringWithSubstring(this, referenceA, referenceB))
			{
				failer.failStringWithSubstring(this, "referenceA", "referenceB", "additional info");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
