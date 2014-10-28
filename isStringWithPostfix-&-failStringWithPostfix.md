[StringWithPostfixTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/strings/StringWithPostfixTest.java):

	// 3rd - normal cases
	
	@Test
	public void testStringNullWithNullPrefixNoFail() {
		String referenceA = null;
		String referenceB = null;
		{
			if(checker.isStringWithPostfix(this, referenceA, referenceB))
			{
				failer.failStringWithPostfix(this, "referenceA", "referenceB");
			}
		}
		assertTrue("Expected referenceA & referenceB to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringEmptyWithNullPrefixNoFail() {
		String referenceA = "";
		String referenceB = null;
		{
			if(checker.isStringWithPostfix(this, referenceA, referenceB))
			{
				failer.failStringWithPostfix(this, "referenceA", "referenceB");
			}
		}
		assertTrue("Expected referenceA & referenceB to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringNonEmptyWithNullPrefixNoFail() {
		String referenceA = "okay";
		String referenceB = null;
		{
			if(checker.isStringWithPostfix(this, referenceA, referenceB))
			{
				failer.failStringWithPostfix(this, "referenceA", "referenceB");
			}
		}
		assertTrue("Expected referenceA & referenceB to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	
	@Test
	public void testStringNullWithEmptyPrefixNoFail() {
		String referenceA = null;
		String referenceB = "";
		{
			if(checker.isStringWithPostfix(this, referenceA, referenceB))
			{
				failer.failStringWithPostfix(this, "referenceA", "referenceB");
			}
		}
		assertTrue("Expected referenceA & referenceB to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testStringEmptyWithEmptyPrefixFail() {
		String referenceA = "";
		String referenceB = "";
		try
		{
			if(checker.isStringWithPostfix(this, referenceA, referenceB))
			{
				failer.failStringWithPostfix(this, "referenceA", "referenceB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testStringNonEmptyWithEmptyPrefixFail() {
		String referenceA = "okay";
		String referenceB = "";
		try
		{
			if(checker.isStringWithPostfix(this, referenceA, referenceB))
			{
				failer.failStringWithPostfix(this, "referenceA", "referenceB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test
	public void testStringNonEmptyWithNonMatchingPrefixNoFail() {
		String referenceA = "okay";
		String referenceB = "xyz";
		{
			if(checker.isStringWithPostfix(this, referenceA, referenceB))
			{
				failer.failStringWithPostfix(this, "referenceA", "referenceB");
			}
		}
		assertTrue("Expected referenceA & referenceB to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testStringNonEmptyWithMatchingPrefixFail() {
		String referenceA = "okay";
		String referenceB = "y";
		try
		{
			if(checker.isStringWithPostfix(this, referenceA, referenceB))
			{
				failer.failStringWithPostfix(this, "referenceA", "referenceB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testStringNonEmptyWithMatchingPrefixFailMessage() {
		String referenceA = "okay";
		String referenceB = "ay";
		try
		{
			if(checker.isStringWithPostfix(this, referenceA, referenceB))
			{
				failer.failStringWithPostfix(this, "referenceA", "referenceB", "additional info");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testStringNonEmptyWithSelfPrefixFailMessage() {
		String referenceA = "okay";
		String referenceB = referenceA;
		try
		{
			if(checker.isStringWithPostfix(this, referenceA, referenceB))
			{
				failer.failStringWithPostfix(this, "referenceA", "referenceB", "additional info");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}

